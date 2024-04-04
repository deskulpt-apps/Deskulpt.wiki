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
