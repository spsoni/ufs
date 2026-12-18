# Dependencies and their upkeep (as on main)

## What is in place
- **Runtime:** the library has no required dependencies. The `s3` extra adds `boto3>=1.34`.
  Lockfile changes therefore affect only development and CI environments, not users.
- **Lockfile:** `uv.lock` holds every group (dev, docs). CI runs `uv sync --locked`.
- **Security baseline (2026-12-18):** pip-audit over all groups finds 0 known vulnerabilities.
  filelock (transitive, via pre-commit and virtualenv) moved from 4.2.11 to 4.6.1, which cleared
  30 advisories.
- **Dependabot:** weekly, one grouped PR per ecosystem: `python` (uv, all packages) and
  `github-actions` (all actions). Security updates still come as their own PRs.

## How to refresh dependencies
1. Branch off `origin/main`.
2. Find candidates with `uv lock --upgrade --dry-run`, or run it and read the `Updated` list.
3. A plain `uv lock --upgrade` also takes **transitive major** versions that nothing pins
   (on 2026-12-18: cryptography 51, python-dateutil 4, pymdown-extensions 14). For a
   patch/minor-only refresh, restore the lock and upgrade per package: `uv lock -P a -P b ...`,
   leaving the majors out.
4. Audit: `uv export --frozen --all-groups --no-hashes --no-emit-project -o req.txt`, then
   `uvx pip-audit -r req.txt --no-deps --disable-pip`.
5. Gates: `ruff check .`, `ruff format --check .`, `mypy ufs tests`, `pytest`, `uv build`,
   `mkdocs build --strict` (docs group).

## Held for a decision
- Transitive majors listed above (taken later, deliberately).
- GitHub Actions majors (#5–#9: checkout 7, upload-artifact 7, download-artifact 8,
  deploy-pages 5, upload-pages-artifact 5): the owner decides.

## History
- 2026-12-18, PR #12 (merge 9acbb69): filelock security fix, 25 in-range bumps, grouped
  Dependabot. Closed #10 and #11 as superseded.
