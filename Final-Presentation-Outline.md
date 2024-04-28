Date of Presentation: 2024/05/07

Requirement: 
- Technical Presentation (10min)
- Demo (10min)
- Discussion / Reflection (2min)

## Technical Presentation (10 min)

### Code Walkthrough

- Explain code in high-level: what does a particular class do?
- Show the tests related to the classes
- Each member should cover in depth one component

  List of Topics
  - Bundler
  - Tauri Command (Rust backend + Tauri Command)
  - Frontend API Wrapper (NPM Package, Manipulation of AST)
  - Tray Icon
  - Widget State Management
  - ..

  Task Allocation
  - Xinyu: 
  - Charlie: 
  - Romee: 
  - Frank: 

### Lesson learned

- Redesign / Refactor
  - Switch from class component to functional component. Several closed PRs, refactored before merging into main branch.
  - Migration to Tauri v2 beta for more powerful apis (`setAlwaysOnBottom()`)
  - ...
- Problems
  - ...
- Limitations of framework / Workaround for a nasty bug
  - The timing is a bit unfortunate. We have to use either use Tauri v2 beta, or use Tauri v1 with platform-specific codes. We choose to migrate to Tauri v2 beta, and do necesssary refactoring once Tauri v2 is released.
 
## Demo (10 min)

Demonstrate all features of the software. Mention those that are not fully working as well

### Features to-be-shown

This is a list of features we want to demonstrate using our demo widgets

### Widgets to use

## Discussion / Reflection (2 min)



