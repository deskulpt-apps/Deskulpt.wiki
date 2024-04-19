# 2024/04/19

## Tasks done this week

- Determined the architecture of how to provide `react`
- Published corresponding npm package to `@deskulpt-test/react`
- Reviewed and merged 10+ PR: making widget draggable; improving format and linting workflow; adding react boundary to catch rendering errors; displaying manager window using system tray; etc.

## Remaining work

- Sink and float canvas (system-dependent, [#39](https://github.com/CSCI-SHU-410-SE-Project/Deskulpt/issues/39))
- Extend widget API ([#35](https://github.com/CSCI-SHU-410-SE-Project/Deskulpt/pull/35) TBD soon)
- Typescript support (bundler parsing; npm packages)
- Widget layout
- Widget manager (system tray [merged]; ref Rainmeter)
- External dependencies (hard)

# 2024/04/12

- Command protocol: return `Result<T, String>`
  - Why not `InvokeError`? Implementation is private, not customizable stringify output.
  - Replace the old `CommandOut` stuff

## Future Work

- Frank (Xinyu): Adjust canvas layout
  - Make the window fullscreen, transparent, and below desktop icons
  - Make each widget div draggable
  - Experiment cross-platform
- Xinyu: Widget API
  - Frontend widget API wrapper (how to create widget-specific API)
  - How to tweak import statements?
- Yao: Support TypeScript
- Yao: Support external dependencies
- Romee: Review #23, #24, more tests and macOS tests

# 2024/04/06

## Widget API

- Realize in the form of Tauri plugin, start with a minimal demo.
- How do we restrict users' access only to these exposed API but not to our internal commands?
- Can we allow user to do something like `import { ... } from "@deskulpt/api"`? The final resolution would be to bind the API on the `window` global object.

## Tests

- Romee: `bundler.rs` unit tests.
- Yao: `config.rs` unit test.
- Yao: `commands.rs` unit test (using Tauri test framework, in particular for our internal commands).
- Xinyu: Widget API (after the framework is established, unit test).

## Discussion

- Do we want something like Docker to be able to test on other platforms?
  - Docker does not have GUI.
  - Use virtual machine to test different platforms (Romee and Frank will investigate).
- Check if the following method work for resolving React and deskulpt widget api dependency (after widget api framework pr)
  
  Method: import map + js script

  Widget code
  ```javascript
  import React from "@deskulpt/react"
  import { shout } from "@deskulpt/shout"
  ```

  Source of dependencies
  ```javascript
  // `src/widget_dependencies/default_dependencies.js`
  // map `@deskulpt/react` to blob url of this script
  const React = window.__DESKULPT__.defaultDeps.React;
  ```

  ```javascript
  // `src/widget_dependencies/widget_api.js`
  // map `@deskulpt/shout` to blob url of this script
  async function shout(text) {
    try {
      const result = await window.__TAURI_INVOKE__(
        {cmd: "plugin:widget_api|shout_text", text: text }
      );
      console.log(result);
      return result;
    } catch (error) {
      console.error(error);
    }
  }
  ```

  Import map
  ```javascript
  <script type="importmap">
  {
    "imports": {
      "@deskulpt/react": "blob:///...default_dependencies.js"
      "@deskulpt/widget_api": "blob:///...widget_api.js"
    }
  }
  </script>
  ```

## Next steps

- Yao: Solve [#6](https://github.com/CSCI-SHU-410-SE-Project/Deskulpt/issues/6).
- Xinyu: Format the canvas window.
- Frank: Familiarize with `React`, try to write some simple widgets.
- Yao: Set up test and codecov GitHub workflows.
- Xinyu: Extend widget APIs.  

# 2024/03/29

## GitHub workflow

We use GitHub workflow for CI and better consistency. In particular:

- We use `.github/workflows/build.yaml` to test if Deskulpt can be built on Ubuntu/Mac/Windows (this currently does not provide the actual artifact).
- We use `.github/workflows/lint-core.yaml` to test if Deskulpt code pass linting checks.

Both of the above are done in two scenarios:

- `push.branch: main`, i.e., when someone pushes to `main` branch (most likely when a PR is merged into `main`)
- `pull_request.branch: main`, i.e., when someone commits to a pull request that is targeted towards `main`.
 
## Homework 5

We divide into two pairs to write unit tests for two components of Deskulpt:

- **Yao & Romee**: bundler
- **Xinyu & Frank**: widget manager

# Earlier Meetings

Our earlier meeting records were held in Notion, but due to its storage limits we have migrated to GitHub wiki. You can check our earlier meeting records at [this published Notion site](https://traveling-jet-a9d.notion.site/889ca4a0398645c8967bed9b2a2af28e?v=b9c83762e6c6497da2b1aecf3e928eae&pvs=4).
