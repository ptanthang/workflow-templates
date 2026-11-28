# workflow-templates

Reusable GitHub Actions workflows.

## Contents

- [Usage](#usage)
- [Workflows](#workflows)
- [Versioning](#versioning)

## Usage

Reference from a caller repo:

```yaml
jobs:
  lint:
    uses: thangphan/workflow-templates/.github/workflows/commit-msg-lint.yml@v1
```

## Workflows

- `commit-msg-lint.yml` - validates PR commit subjects against Conventional Commits.
- `secret-scanning.yml` - runs gitleaks on checkout history.
- `sqlfluff-lint.yml` - lints SQL. Inputs: `dialect`, `python-version`, `sqlfluff-version`, `paths`.

## Versioning

- Immutable tags: `v1.0.0`, `v1.1.0`, ...
- Moving major tag `v1` retargets to the latest non-breaking release.
- Callers pin `@v1` to auto-receive non-breaking updates. Breaking changes ship as `v2`.
