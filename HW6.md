# Group 1 COR

We use Chain of Responsibility (COR) design pattern in [bunder](https://github.com/CSCI-SHU-410-SE-Project/Deskulpt/blob/main/src-tauri/src/bundler.rs).

By definition, "Chain of Responsibility is a behavioral design pattern that lets you pass requests along a chain of handlers. Upon receiving a request, each handler decides either to process the request or to pass it to the next handler in the chain".

In our project, we inherite `Bundler` from `swc_bundler`, its execution follows the chain: Path Resolver --> Path Loader --> AST Transform --> Bundler --> Emitter. In specific, we follow this chain of responsibility and implement the following parts:

1. We firstly implemented `PathResolver`, which is in charge of resolving the module specifiers in the import statements. If `path` refers to a file then it is directly returned. Otherwise, `path` with each extension in [`EXTENSIONS`] is tried in order.

The code implementation for this part is:
```rust
struct PathResolver {
    root: PathBuf,
}

impl PathResolver {
    /// Helper function for resolving a path by treating it as a file.
    ///
    /// If `path` refers to a file then it is directly returned. Otherwise, `path` with
    /// each extension in [`EXTENSIONS`] is tried in order.
    fn resolve_as_file(&self, path: &Path) -> Result<PathBuf, Error> {
        if path.is_file() {
            // Early return if `path` is directly a file
            return Ok(path.to_path_buf());
        }

        if let Some(name) = path.file_name() {
            let mut ext_path = path.to_path_buf();
            let name = name.to_string_lossy();

            // Try all extensions we support for importing
            for ext in EXTENSIONS {
                ext_path.set_file_name(format!("{name}.{ext}"));
                if ext_path.is_file() {
                    return Ok(ext_path);
                }
            }
        }
        bail!("File resolution failed")
    }

    /// Helper function for the [`Resolve`] trait.
    ///
    /// Note that errors emitted here do not need to provide information about `base`
    /// and `module_specifier` because the call to this function should have already
    /// been wrapped in an SWC context that provides this information.
    fn resolve_filename(
        &self,
        base: &FileName,
        module_specifier: &str,
    ) -> Result<FileName, Error> {
        let base = match base {
            FileName::Real(v) => v,
            _ => bail!("Invalid base for resolution: '{base}'"),
        };

        // Determine the base directory (or `base` itself if already a directory)
        let base_dir = if base.is_file() {
            // If failed to get the parent directory then use the cwd
            base.parent().unwrap_or_else(|| Path::new("."))
        } else {
            base
        };

        let spec_path = Path::new(module_specifier);
        // Absolute paths are not supported
        if spec_path.is_absolute() {
            bail!("Absolute imports are not supported; use relative imports instead");
        }

        // If not absolute, then it should be either relative, a node module, or a URL;
        // we support only relative import among these types
        let mut components = spec_path.components();
        if let Some(Component::CurDir | Component::ParentDir) = components.next() {
            let path = base_dir.join(module_specifier).clean();

            // Try to resolve by treating `path` as a file first, otherwise try by
            // looking for an `index` file under `path` as a directory
            let resolved_path = self
                .resolve_as_file(&path)
                .or_else(|_| self.resolve_as_file(&path.join("index")))?;

            // Reject if the resolved path goes beyond the root
            if !resolved_path.starts_with(&self.root) {
                bail!(
                    "Relative imports should not go beyond the root '{}'",
                    self.root.display(),
                );
            }
            return Ok(FileName::Real(resolved_path));
        }

        bail!(
            "node_modules imports should be explicitly included in package.json to \
            avoid being bundled at runtime; URL imports are not supported, one should \
            vendor its source to local and use a relative import instead"
        )
    }
}

impl Resolve for PathResolver {
    fn resolve(
        &self,
        base: &FileName,
        module_specifier: &str,
    ) -> Result<Resolution, Error> {
        self.resolve_filename(base, module_specifier)
            .map(|filename| Resolution { filename, slug: None })
    }
}

```

2. Next, we need `PathLoader` to parse the source file into a module AST. The code implementation is
  
```rust
struct PathLoader(Lrc<SourceMap>);

impl Load for PathLoader {
    fn load(&self, file: &FileName) -> Result<ModuleData, Error> {
        let fm = match file {
            FileName::Real(path) => self.0.load_file(path)?,
            _ => unreachable!(),
        };

        // @Charlie-XIAO: maybe need to use Syntax::TypeScript based on file extension
        let syntax = Syntax::Es(EsConfig { jsx: true, ..Default::default() });

        // Parse the file as a module; note that transformations are not applied here,
        // because per-file transformations may lead to unexpected results when bundled
        // together; instead, transformations are postponed until the bundling phase
        match parse_file_as_module(&fm, syntax, Default::default(), None, &mut vec![]) {
            Ok(module) => Ok(ModuleData { fm, module, helpers: Default::default() }),
            Err(err) => {
                // The error handler requires a destination for the emitter writer that
                // implements `Write`; a buffer implements `Write` but its borrowed
                // reference does not, causing the handler to take ownership of the
                // buffer, making us unable to read from it later (and the buffer is
                // made private in the handler); the workaround is to use a temporary
                // file and access its content later by its path (we require the file to
                // live only for a short time so this is relatively safe)
                let mut err_msg = String::new();
                {
                    let context = format!(
                        "Parsing error occurred but failed to emit the formatted error \
                        analysis; falling back to raw version: {err:?}"
                    );
                    let buffer = NamedTempFile::new().context(context.clone())?;
                    let buffer_path = buffer.path().to_path_buf();
                    let handler = Handler::with_emitter_writer(
                        Box::new(buffer),
                        Some(self.0.clone()),
                    );
                    err.into_diagnostic(&handler).emit();
                    File::open(buffer_path)
                        .context(context.clone())?
                        .read_to_string(&mut err_msg)
                        .context(context.clone())?;
                }
                bail!(err_msg);
            },
        }
    }
}
```

3. As for putting these steps together, we create a new `Bundler` from `swc_bundler` and bind it with our `PathResolver` and `PathLoader`, the code implementation for this part is
   
```rust
let mut bundler = Bundler::new(
    &globals,
    cm.clone(),
    PathLoader(cm.clone()),
    // The path resolver produces paths with the \\?\ prefix on Windows, and since
    // we need to compare paths with the root we canonicalize the root path here to
    // get the same prefix; XXX not sure if there will be symlink issues
    PathResolver { root: root.canonicalize()?.to_path_buf() },
    // We must disabled the default tree-shaking by the SWC bundler, otherwise it
    // will remove unused `React` variables, which is required by the JSX transform
    swc_bundler::Config {
        external_modules,
        disable_dce: true,
        ..Default::default()
    },
    Box::new(NoopHook),
);
```

When `bundler.bundle` is called, the chain of responsibility introduced above will perform. 

# Group 2 Proxy