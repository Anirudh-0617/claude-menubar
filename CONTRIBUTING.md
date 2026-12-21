# Contributing to claude-menubar

A macOS menu-bar app (Python + rumps/PyObjC) that shows Claude usage from the menu bar.

## Development setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 claude_counter.py
```

Or use the provided scripts: `./install.sh` to install, `./rebuild.sh` to rebuild the app bundle (`setup.py` drives packaging; `AppIcon.icns` is the app icon).

## Debugging

- `python3 diagnose.py` collects environment/credential diagnostics — run it before filing a bug, and redact any tokens before sharing output.
- Credentials are handled via the macOS Keychain (`keyring` + Security framework); never log or commit tokens, cookies, or session data.
- `dist/` and `build/` are generated output; do not hand-edit them.

## Pull requests

- One logical change per PR; state your macOS and Python versions and how you tested (menu-bar behaviour is hard to cover with unit tests).
- Keep platform-specific code behind clear checks so the Windows sibling project can mirror fixes.
