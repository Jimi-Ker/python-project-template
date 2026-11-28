# project-name

<One or two sentences: what this project does and for whom.>

## Layout
- `src/project_name/`: package code
- `tests/`: pytest

## Commands
- Setup: `python3 -m venv .venv && .venv/bin/pip install -e ".[dev]" && .venv/bin/pre-commit install`
- Test: `.venv/bin/pytest -q`
- Lint: `.venv/bin/ruff check .`

## Conventions
- Run tests and lint before every commit (the pre-commit hook does this; never bypass with `--no-verify`).
- Work on a branch, merge via PR. Never commit to `main`.
- Secrets live in `.env` (gitignored). Never commit tokens, data or exports.
- Keep modules small and independently testable; mock external APIs in tests.
- Check an external API's real behaviour with a small spike before designing around it.
- <Add project-specific rules here.>
