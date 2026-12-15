# CalmCI Lite — Two Standalone GitHub Actions Workflows

Two commented, ready-to-copy GitHub Actions workflows with full 40-character SHA pinning, explicit `permissions: contents: read`, concurrency cancellation, and job timeouts. Both files pass `actionlint`.

## What is included

```text
workflows/
  workflow-hygiene.yml   PR guard rail for SHA-pinned actions and top-level permissions
  ci-gate-minimal.yml    Minimal path-filtered monorepo CI with an always-run "CI gate" job
```

### 1. `workflows/workflow-hygiene.yml` (`Workflow hygiene`)

Runs on `pull_request` (10-minute timeout, `ubuntu-24.04`, read-only token) and scans every `.yml` / `.yaml` file under `.github/workflows/`. It fails the pull request if any workflow:

1. References a non-local `uses:` target that is not pinned to a full 40-character hex commit SHA (local `./*` paths and `docker://*` references are skipped), or
2. Lacks a top-level `permissions:` block.

The check uses plain `bash`, `find`, `grep`, and `sed` — no third-party security action to audit or trust.

### 2. `workflows/ci-gate-minimal.yml` (`CI (minimal gate)`)

Runs on `pull_request` (`ubuntu-24.04`, read-only token) and demonstrates the required-check fix for path-filtered workflows:

- If branch protection requires a path-filtered job (for example `ci-web`) and a PR only touches `apps/api/`, GitHub skips `ci-web`, and a skipped required check blocks the merge.
- `changes` runs `git diff --name-only` (`fetch-depth: 0`) against `base.sha` and `head.sha`, matching `apps/web/*`, `apps/api/*`, and `.github/workflows/*` (workflow edits trigger both areas).
- `ci-web` and `ci-api` run only when their matching output is `true` (15-minute timeout each, with placeholder `run:` commands).
- `ci-gate` (`CI gate`, `if: always()`, 5-minute timeout) always runs and passes only when `changes` succeeded and every downstream job is either `success` or `skipped`.

## How to use

### Workflow hygiene (about 1 minute)

1. Copy `workflows/workflow-hygiene.yml` into your repository at `.github/workflows/workflow-hygiene.yml`.
2. Commit on a branch and open a pull request. No inputs or secrets are required.
3. Fix any reported `::error` annotations (unpinned `uses:` or missing top-level `permissions:`).

### Minimal CI gate (about 5 minutes)

1. Copy `workflows/ci-gate-minimal.yml` into `.github/workflows/ci-gate-minimal.yml`.
2. In the `Detect changed areas` step, edit the shell `case` patterns (`apps/web/*`, `apps/api/*`) to match your repository layout.
3. Replace the placeholder `run:` commands in `ci-web` and `ci-api` with your real lint, test, and build steps.
4. In GitHub **Settings → Branches** (or **Rules → Rulesets**), require **only** the check named `CI gate`. Do not mark `ci-web` or `ci-api` as required.

### Updating the pinned action SHA

Both files pin `actions/checkout` to `v7.0.1` (`3d3c42e5aac5ba805825da76410c181273ba90b1`). Pins age; to refresh a tag to its commit SHA:

```bash
git ls-remote https://github.com/actions/checkout "refs/tags/v7.0.1" "refs/tags/v7.0.1^{}"
```

Use the SHA from the `^{}` line if present (annotated tag), otherwise the first line. Dependabot (`package-ecosystem: github-actions`) can also keep SHA pins updated automatically.

## Limits

- **`workflow-hygiene.yml`**: Uses a simple line-based `grep`/`sed` pattern on `uses:` lines and `^permissions:`. It will not parse unusual YAML layouts (such as flow-style maps or YAML anchors). Treat it as a lightweight PR guard rail, not a replacement for `actionlint`, `zizmor`, or code review. It does not include dependency review.
- **`ci-gate-minimal.yml`**: Covers two fixed areas (`web` and `api`) with placeholder steps, triggers on `pull_request` only, uses `fetch-depth: 0` (which adds clone time on large histories), and has no `workflow_call` reusable-workflow wiring. Enforcing `CI gate` as a required check via branch protection or rulesets requires a public repository or a paid GitHub plan for private repositories.
- **No warranty**: Review and test both files in your own repository before relying on them.

## Related

- [calmci-speedup-examples](https://github.com/baistiac/calmci-speedup-examples): free example workflows for caching, path filters (with the same always-running gate), matrix trimming and Docker builds.
- [PinLens](https://marketplace.visualstudio.com/items?itemName=baistiac.pinlens): free VS Code extension that makes SHA-pinned actions readable.
- [GitHub Actions CI Speed-Up Guide](https://buy.polar.sh/polar_cl_fWhAqV3aN3KGwGvwAwUsbLN0ns5hgoR3BOMFu05EHAS?utm_source=github&utm_medium=readme&utm_campaign=speedup-guide&utm_content=readme) (US$7, paid; disclosure: I wrote it and sell it) explains the speed-up examples.

## Full paid pack

If you want the complete setup, the **CalmCI Reusable GitHub Actions Workflow Pack** (US$19, one-time) adds 10 full commented templates — reusable Node.js, Python, and Go CI workflows, Docker build/push to GHCR, monorepo path filters wired to reusable workflows, tag releases with `SHA256SUMS`, AWS OIDC deploy (with dry-run mode), Terraform plan/apply, and the full security baseline with dependency review — plus example callers, full documentation, and a verification test-repo script: https://baistiac.github.io/calmci-site/?utm_source=github&utm_medium=repo&utm_campaign=calmci-lite&utm_content=lite-readme

## License (MIT-style — CalmCI Lite only)

Copyright (c) 2026 CalmCI

Permission is hereby granted, free of charge, to any person obtaining a copy of the two workflow files in this CalmCI Lite package (`workflows/workflow-hygiene.yml` and `workflows/ci-gate-minimal.yml`) and this README, to use, copy, modify, merge, publish, and distribute them freely in personal, open-source, or commercial projects, provided that the copyright notice and this permission notice are included in copies or substantial portions of these files.

THESE FILES ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY ARISING FROM THE USE OF THESE FILES.

*(Note: This free MIT-style grant applies only to the two files in CalmCI Lite and does not apply to the paid CalmCI Reusable GitHub Actions Workflow Pack.)*
