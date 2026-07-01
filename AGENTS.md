# Agent Guide: todo-scout

## Summary
Scan codebases for TODO/FIXME/HACK comments with git blame context, generate structured reports.

## Issue
There is exactly one open issue (#1) in this repo. Implement it.

## Implementation notes
Build a Python CLI using argparse, pathlib, and regex that recursively scans a project directory for TODO/FIXME/HACK/XXX comments in all text files (respecting .gitignore via gitignore-parser or pathspec). For each match, capture the file path, line number, comment text, and surrounding context lines (configurable context window). Add optional git blame integration (subprocess call to `git blame -L`) to annotate each TODO with author name, email, and date. Support three output formats: human-readable terminal (with pygments or rich for highlighting), JSON (stdout), and markdown (file). Accept --warn-at and --fail-at thresholds for CI exit codes. Scope: single Python package with console_scripts entry point, pyproject.toml, and a GitHub Actions CI matrix (py3.10-3.13). Acceptance criteria: works on any project regardless of language, respects .gitignore, git blame works on git repos and degrades gracefully on non-git dirs, --fail-at triggers non-zero exit.

## Conventions
- Branch naming: `feat/description`
- Commits: Conventional Commits (`feat:`, `fix:`, `docs:`)
- PR must close `#1`
- Squash merge on approval
