# watchkeeper-tools

Phase 1 platform Tool Registry repo for [Watchkeeper](https://github.com/vadimtrunov/watchkeepers).

This repo hosts the **shared CI workflow template** that every Watchkeeper tool repo — the platform repo itself AND every customer-private tool repo — consumes via a single `workflow_call` reference.

## What's in here

- `.github/workflows/tool-ci.yml` — the reusable workflow shipped by Watchkeeper milestone M9.4.d. Runs the four gates the in-process AI reviewer also runs (`typecheck`, `undeclared_fs_net`, `vitest`, `capability_declaration`) plus an optional signing step on merge.

## Adopting from a tool repo

Drop the following at `.github/workflows/ci.yml` in your tool repo:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  tool-ci:
    uses: vadimtrunov/watchkeeper-tools/.github/workflows/tool-ci.yml@v1.0.0
    with:
      coverage_threshold: 80
      enable_signing: false
```

Pin `@v1.0.0` (or any tagged release). The canonical operator-side adoption guide lives in [`docs/operator-runbook.md`](https://github.com/vadimtrunov/watchkeepers/blob/main/docs/operator-runbook.md) of the main Watchkeeper repo (section "Adopting the shared Tool CI workflow template").

## Canonical source

The workflow YAML in this repo is a byte-for-byte mirror of [`tools-builtin/ci-template/tool-ci.yml`](https://github.com/vadimtrunov/watchkeepers/blob/main/tools-builtin/ci-template/tool-ci.yml) in the main Watchkeeper repository. A Go contract test (`core/pkg/approval/tool_ci_template_test.go`) pins parity between the two locations. Updates land in the main repo first and are mirrored here at release time.

## License

MIT — see [LICENSE](./LICENSE).
