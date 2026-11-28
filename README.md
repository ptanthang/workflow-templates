# workflow-templates

Reusable GitHub Actions workflows.

## Contents

- [Usage](#usage)
- [Workflows](#workflows)
- [Versioning](#versioning)
- [Development](#development)
- [Publishing a new version](#publishing-a-new-version)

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

## Development

1. Branch off `main`: `git checkout -b feat/<name>`.
2. Edit workflows in `.github/workflows/`.
3. Test from a caller repo by pinning to your branch:

   ```yaml
   uses: thangphan/workflow-templates/.github/workflows/<file>.yml@feat/<name>
   ```

4. Open a PR against `main`. Use Conventional Commits (`feat:`, `fix:`, `chore:`, `feat!:` for breaking).

## Publishing a new version

After merging to `main`:

1. Pick the next SemVer tag based on commit type:
   - `fix:` -> patch (`v1.0.1`)
   - `feat:` -> minor (`v1.1.0`)
   - `feat!:` or `BREAKING CHANGE` -> major (`v2.0.0`)
2. Tag and push the immutable version:

   ```sh
   git tag -a v1.1.0 -m "v1.1.0"
   git push origin v1.1.0
   ```

3. Retarget the moving major tag (non-breaking releases only):

   ```sh
   git tag -f v1 v1.1.0
   git push -f origin v1
   ```

4. For breaking changes, create a new major tag (`v2`) instead of moving `v1`.
5. Create a GitHub release from the new tag with notes.
