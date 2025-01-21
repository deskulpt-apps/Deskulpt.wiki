# Development

## Basics

The following are the most commonly used commands for running Deskulpt in development. Place your widgets under the `./target/debug/widgets/` directory.

```bash
pnpm install                                         # If you haven't installed frontend dependencies
pnpm tauri dev                                       # For development
pnpm tauri build --debug && ./target/debug/deskulpt  # Check that build works
```

Run the following before running Deskulpt if you have made changes to code under `packages/`:

```bash
pnpm build:packages
```

To check that the final installer works:

```bash
pnpm tauri build
```

Then run the installer (locations for which are printed by the above command). Widgets need to be placed under `widgets/` under the directory of the executable. If you are not sure where it is, run the application and click "open widgets directory".

To quickly check that the frontend can be successfully bundled without building the backend and the installers:

```bash
pnpm -C src build
```

## Troubleshooting

Sometimes problems can be solved by simply getting yourself a fresh environment and rerun:

```bash
git clean -Xdf # Then reinstall dependencies and rerun
```

Outdated Rust toolchains may be updated by:

```bash
rustup self update
rustup update
```

# Code Quality

## Tools

When submitting a pull request, the CI will check for errors. Pre-commit hooks will also perform partial checks. To run manually:

```
pnpm format
pnpm lint
```

Add `:js` for frontend-only and add `:rs` for backend only. Add `:check` if you do not want auto-fix. For instance, `pnpm lint:js:check` lints only the frontend without auto-fixes.

If using VSCode and you want to have format-on-save, try to add the following in `.vscode/settings.json` if you want it only for this repository, or in your global `settings.json` (Ctrl/Cmd+Shift+P, Open User Settings (JSON)). You will need `esbenp.prettier-vscode` and `rust-lang.rust-analyzer` extensions installed.

```json
"[javascript][javascriptreact][typescript][typescriptreact]": {
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"[rust]": {
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "rust-lang.rust-analyzer"
},
```

## Unchecked Conventions

There are some conventions that cannot be catched by the tools: TODO.