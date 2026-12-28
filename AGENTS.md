# AGENTS.md — Working Guide for AI Agents on `scoop-bucket`

`nomancry-inprod/scoop-bucket` is the official [Scoop](https://scoop.sh) package bucket for **[NC (Nomancry)](https://github.com/nomancry-inprod/nomancry)** on Windows.

## Core Invariants

1. **Valid JSON manifests**: Validate every manifest under `bucket/` with `python3 -m json.tool bucket/*.json`.
2. **SHA-256 verification**: Every Windows release archive `hash` must match the official `SHA256SUMS` published in `nomancry-inprod/nomancry`.
3. **Brand & Extension Policy**: Use strictly **`nc`**, **`nomancry-inprod`**, and **`.nc`** in all new docs and manifests. Do not introduce legacy brand names or deprecated extensions.

## Repository Map

| Path | Responsibility |
| :--- | :--- |
| `bucket/` | Scoop JSON package manifests |
| `assets/brand/` | Monochrome Nomancry banner and logo assets |
| `README.md` | Windows installation instructions |

## Local Verification

```sh
python3 -m json.tool bucket/*.json > /dev/null
```

## Versioning & Release Policy

- Follow **`MAJOR.FEATURE.HOTFIX`** (`X.Y.Z`): Major = breaking/architecture changes, Feature = backward-compatible features, Hotfix = bug/security fixes.
- **Never** bump manifest versions or cut release tags autonomously unless explicitly instructed by the maintainer.

## Git & Pull Request Workflow

- Never push directly to `main`. Create a descriptive branch (`docs/...`, `feat/...`, `fix/...`), commit docs-only changes with `[skip ci]`, self-review `git diff`, open a PR against `main`, and merge via `gh pr merge --squash --delete-branch`.
