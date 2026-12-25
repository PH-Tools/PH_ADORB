---
DATE: 2026-07-15
STATUS: CANONICAL
---

# PH-ADORB — Tech Stack

## Runtime

- **CPython ≥ 3.10.** A numeric library — not IPy2.7, not loaded into Rhino. The Grasshopper side calls it via subprocess.

## Dependencies

Runtime (`pyproject.toml`): `honeybee-energy`, `honeybee-revive`, `pandas`, `plotly`, `ph-units`, `rich`.
Dev extras: `black`, `isort`, `pytest`, `coverage`.

## Packaging

- setuptools + wheel; single package `ph_adorb`. Published to PyPI as **`PH-ADORB`**.

## Testing

- **pytest** — `python -m pytest`. Coverage via `coverage` (100% target; HTML → `_coverage_html/`).
- Tests in `tests/`, mirroring the package.

## Formatting

- **Black** + **isort**.

## Versioning & release

- **`main` requires CI and allows auto-merge.** The ruleset *main: CI must pass* requires the PR checks, so a PR can arm auto-merge and GitHub merges it once they pass. Repository admins (direct planning pushes) and the deploy key *Release bump (CI)* bypass it. The release job in `.github/workflows/ci.yml` pushes with that key (secret `RELEASE_DEPLOY_KEY`), because GitHub Actions' own token cannot bypass a repository ruleset. The key is written to disk only inside the push step; checkout keeps no credentials, so the dependencies, builds and tests in the same job never see it. Version commits carry `[skip ci]` (`message` under `[tool.bumpversion]`), and the job checks the marker before it pushes. An empty secret, a removed or read-only key, or a missing bypass all fail the release at the push step, before anything is published: fix the key or the ruleset, then run the workflow again.
- A push to `main` releases a version if anything outside `planning/`, `context/`, `docs/`, `.github/`, markdown and `.gitignore` changed since the latest release tag, whichever push brought it. A push that lands during a release makes that release's version push fail; the run of the later push then releases both changes, even if that push holds only docs.
- Version in `pyproject.toml` `[project] version`. GitHub-Release-driven build/deploy via `.github/workflows/ci.yml`.

## Docs

- `docs/` is a **spoke** in the ph-docs Astro hub: `index.md`, `nav.yml`, plus hand-authored `getting-started.md`, `architecture.md`, `concepts.md`, `cli-usage.md`. Do not restructure `docs/`; keep `nav.yml` current. See `docs/.instructions.md`. The docs are mid-rewrite — see `planning/docs-rewrite-plan.md`.

## Reference material

- `_reference/` holds the Phius standard PDFs, the ADORB cost-calculation-method appendix, and the assessment workbook — the source method this library implements. Read-only reference; not part of the package.
