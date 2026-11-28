# project-name

<One-line description.>

## Using this template

1. On GitHub click **Use this template** and create your repo.
2. Clone it, then rename the placeholders:
   - folder `src/project_name/` to your package name
   - `project_name` / `project-name` in `pyproject.toml`, `tests/test_smoke.py`, `CLAUDE.md` and this README
3. Fill in `CLAUDE.md` (description and project-specific rules) and replace this section.
4. Run the setup below and confirm `pytest` passes before your first commit.
5. Check the **Actions** tab shows a green tick on your first push.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pre-commit install          # runs ruff + pytest before every commit
cp .env.example .env        # then fill in your keys
```

## Development

```bash
pytest -q          # tests
ruff check .       # lint
```

- Work on a branch and merge through a pull request. Don't commit to `main`.
- The pre-commit hook and GitHub Actions CI both run lint and tests. Activate the venv (`source .venv/bin/activate`) before committing, because the hook calls `ruff` and `pytest` from your active environment.
- `.env` and `data/` are gitignored. Never commit secrets.
