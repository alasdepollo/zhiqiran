# Agents

## Cursor Cloud specific instructions

### Project overview

This is a minimal Python/pygame project called **zhiqiran** (知奇然). It contains a single source file at `src/main/test/test.py` with a `Windows` class that logs a welcome message and imports `pygame`.

### Running the application

```bash
python3 -c "import logging; logging.basicConfig(level=logging.INFO); from src.main.test.test import Windows; Windows()"
```

Run from the repository root (`/workspace`). The `src` directory must be on the Python path (running from the repo root handles this via relative import).

### Dependencies

- **Python 3.8+** (environment has 3.12)
- **pygame** — the only external dependency; no `requirements.txt` exists yet, install with `pip3 install pygame`

### Linting

No project-level linter is configured. You can use `python3 -m pyflakes src/` for basic checks. The existing code has `pygame` imported but unused — this is intentional skeleton code and should not be "fixed".

### Testing

No test framework is configured. The single source file can be verified by instantiating the `Windows` class and checking for the `"welcome to zhiqiran"` log message.

### Notes

- There is no `requirements.txt`, `pyproject.toml`, or other dependency manifest. If one is added in the future, the update script should be updated to install from it.
- The `.idea/` directory contains JetBrains IDE configuration (Python 3.8 SDK reference) — this is committed to the repo.
