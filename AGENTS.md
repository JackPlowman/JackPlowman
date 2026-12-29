# JackPlowman Profile — AI Agent Instructions

## Project Overview

GitHub profile repository (`README.md`) displaying Jack Plowman's profile summary, tech radar link, and auto-generated `github-metrics.svg`.

## Key Files

- `README.md`: profile page displayed on GitHub.
- `github-metrics.svg`: auto-updated hourly by `.github/workflows/coding-metrics.yml` using `JackPlowman/coding-metrics` (`colour_profile: dark`, authenticated with `secrets.GH_TOKEN`). Do **not** hand-edit this generated SVG.
- `.github/workflows/`: self-contained CI and automation workflows (`coding-metrics.yml`, `code-checks.yml`, `pull-request-tasks.yml`, `sync-labels.yml`, `clean-caches.yml`, `verify-actions-lock.yml`).
- `.github/tool-configurations/`: centralized linter and scanner configs (`.markdownlint-cli2.jsonc`, `.linkspector.yml`, `.yaml-lint.yml`, `trivy.yml`, `labeller.yml`, `labels.yml`, `pinact.yml`).
- `Justfile` and `.pre-commit-config.yaml`: local quality checks and `prek` hook definitions.

## Commands & Workflows

Run checks from the repository root (`Justfile`):

```bash
just prettier-check       # Check formatting across the repo
just prettier-format      # Format files with Prettier
just format               # Format Justfile
just format-check         # Check Justfile formatting
just editorconfig-check   # Validate .editorconfig compliance
just gitleaks-detect      # Secret scanning
just actionlint-check     # GitHub Actions syntax/lint checks
just zizmor-check         # GitHub Actions security audit (--persona=auditor)
just prek-check           # Validate .pre-commit-config.yaml
just actions-lock-check   # Verify .github/workflows/actions.lock
just install-git-hooks    # Install git hooks via prek
just update               # Relock actions and update prek hooks
```

## Conventions & Hygiene

- Workflows in `.github/workflows/` are self-contained and SHA-pinned; keep `.github/workflows/actions.lock` in sync (`just actions-lock-check`).
- Do not modify `github-metrics.svg` manually—changes are overwritten by the scheduled `coding-metrics.yml` workflow.
- Use LF (`\n`) line endings with a single trailing newline, signed commits, and squash-merge PRs.
