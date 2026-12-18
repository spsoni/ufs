# ufs: notes for agents

A Python library: one object-oriented API for local and S3 files. Python 3.11+, built with uv
and hatchling. Docs are mkdocs-material, published to GitHub Pages.

## Gates (same as CI)
`uv sync --locked`, `ruff check .`, `ruff format --check .`, `mypy ufs tests` (strict),
`pytest` (moto for S3), `uv build`, `uv run --group docs mkdocs build --strict`.

## Conventions
- `docs/` is the published site. Internal records live in `docs/compass/`, which
  `mkdocs.yml` excludes from the build.
- Final stories: `docs/compass/built/<feature>.md`, indexed in `docs/compass/IMPLEMENTED.md`.
- Merge only at the hub-VERIFIED sha: `gh pr merge N --merge --match-head-commit <sha>`.

## Lessons
- 2026-12-18: `uv lock --upgrade` also pulls in **transitive major** versions (cryptography,
  python-dateutil, pymdown-extensions that day). For a patch/minor-only refresh, use
  `uv lock -P <pkg>` per package instead. See `docs/compass/built/dependencies.md`.
- 2026-12-18: run pip-audit on `uv export --all-groups`, not only the runtime deps. The
  filelock advisories sat in a dev-only transitive dependency.
- GitHub's Dependabot alert count on main lags a fix until its next scan. Trust a fresh
  pip-audit run.
