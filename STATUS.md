# ufs: status

Updated 2026-12-18.

## Now
- Idle. The security and dependency refresh is merged (PR #12, 9acbb69). pip-audit finds 0
  known vulnerabilities across all groups.

## Decisions for owner
- GitHub Actions major updates (#5–#9: checkout 7, upload-artifact 7, download-artifact 8,
  deploy-pages 5, upload-pages-artifact 5). Dependabot will offer them as one grouped PR.
- Transitive majors held back: cryptography 51, python-dateutil 4, pymdown-extensions 14
  (dev/docs only).

## Next
- Nothing scheduled.
