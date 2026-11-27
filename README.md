# TorgLink.CI-CD

Canonical CI/CD scripts for the TorgLink product family
(`TorgLink`, and related consumers).

**Source of truth:** https://github.com/TorgLink/TorgLink.CI-CD

Do not keep a parallel long-lived copy of these scripts inside product
repositories. Edit them here, then bump the submodule pointer in each consumer.

## Layout

```
scripts/                      # Build, publish, NSIS, Android helpers
  _common.ps1
  _publish.ps1
  _publish_winforms.ps1
  ci/publish-android-apk.sh
  android/ci-debug.keystore
  ...
README.md
```

Workflow YAML stays in each product repo under `.github/workflows/`. Those
workflows call paths under `scripts/...` after this repository is attached as a
submodule and exposed via a root `scripts` symlink.

## Use in a product repository

1. Add this repository as a submodule (example path used by TorgLink):

   ```bash
   git submodule add https://github.com/TorgLink/TorgLink.CI-CD.git .cursor/TorgLink.CI-CD
   git submodule update --init --recursive
   ```

2. Expose scripts at the repo root with a **directory symlink** (tracked in git):

   ```text
   scripts  ->  .cursor/TorgLink.CI-CD/scripts
   ```

   ```bash
   # Linux / macOS / Git Bash
   ln -s .cursor/TorgLink.CI-CD/scripts scripts
   ```

   ```powershell
   # Windows (Developer Mode or elevated shell)
   cmd /c mklink /D scripts .cursor\TorgLink.CI-CD\scripts
   ```

3. CI must check out submodules recursively:

   ```yaml
   - uses: actions/checkout@v4
     with:
       submodules: recursive
   ```

4. Keep calling `scripts/...` from workflows and local docs.

## Changing a script

1. Edit under `scripts/` in this repository.
2. Commit and push on `main`.
3. In each product repo, update the submodule to the new commit and commit the
   pointer bump.
