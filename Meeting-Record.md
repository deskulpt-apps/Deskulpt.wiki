This page documents the content of our weekly meeting.

# 2024/03/29

## GitHub workflow

We use GitHub workflow for better CI. In specifics, we
- use `.github/workflows/build.yaml` to test if Deskulpt can build on ubuntu / mac / windows
- use `.github/workflows/lint-core.yaml` to test if Deskulpt code pass linting checks

### `push: main` vs `pull request: main`

Both build test and linting test are done in two scenarios
- when someone pushs to `main` branch
- when someone commits to a pull request that is meant to be merged to `main` branch.
 
## Homework 5

We divide into two pairs to write unittests for two components of Deskulpt

- **Charlie & Romee**: Deskulpt Bundler

- **Xinyu & Frank**: Deskulpt Widget Manager
 
## Migration from Notion to GitHub wiki

Due to the storage limits of Notion, we migrate our documentations to GitHub wiki.

# Previous Meeting

Records of previous meeting are documented in Notion and published at [this site](https://traveling-jet-a9d.notion.site/889ca4a0398645c8967bed9b2a2af28e?v=b9c83762e6c6497da2b1aecf3e928eae&pvs=4).
