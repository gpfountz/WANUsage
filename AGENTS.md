<!-- SPDX-FileCopyrightText: 2026 Greg Pfountz -->
<!-- SPDX-License-Identifier: GPL-3.0-only -->

# Python

Use Python for new automation. Annotate variables and function signatures, give
functions clear docstrings, and keep functions focused with meaningful names.

# Git workflow

- Make every change on its own branch, created from a freshly fetched
  `origin/main`: `git fetch origin && git switch -c <branch> origin/main`.
  Never commit to or push `main` directly.
- When a change is ready, always commit it, push the branch, and open a pull request
  against `main` without waiting to be asked. Further work for an open pull request
  goes on the same branch.
- Merge a pull request only when the user asks. Use a merge commit unless the user names
  squash or rebase. First bring the branch up to date (see below) and confirm CI passes.
- Validate changes with `.venv/bin/python -m pytest`, `.venv/bin/ruff check .`, and
  `.venv/bin/mypy src scripts tests` before opening a pull request.

# Application versioning

- `src/wanusage/__init__.py` is the only application version source.
  Never edit the version by hand; keep platform build identifiers separate.
- Install the clone-local hooks before the first commit:
  `.venv/bin/python scripts/versioning.py install` (any Python 3.11+ works without the venv).
- Each branch and pull request is one patch increment, applied by the hook at the first
  commit. Further commits to the same branch do not increment again.
- When a change is more than a fix, such as a new user-visible capability or a notable
  behavior change, recommend a minor increment to the user in your reply and the pull
  request description. Apply it only after they agree: run
  `.venv/bin/python scripts/versioning.py kind minor`, then commit the staged version.
- Change the major version only on the user's explicit request, using
  `git -c appVersioning.manual=true commit`.
- If `main` moved ahead of an open pull request, run `git fetch origin`,
  `git merge origin/main`, then `git commit --no-edit` if the hook staged a new
  version, and push. Do not use GitHub's "Update branch" button.
- See [versioning.md](versioning.md) for details.

# Licensing

- Original project material is GPL-3.0-only, copyright 2026 Greg Pfountz. Preserve
  existing notices and add accurate notices to new source files; do not assign
  third-party material the project's copyright or license.
- Keep the canonical LICENSE unchanged. COPYRIGHT and THIRD_PARTY_NOTICES.md are
  included in package metadata and copied into runtime resources during builds.
- Preserve offline `wanusage --license` access, verify actual wheel/sdist contents
  when changing packaging, and follow LICENSING.md for contributions/distribution.
- Licensing work does not authorize deployment or publication.
