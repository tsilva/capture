# Capture setup and integrations

## Install

Dependency resolution keeps the 24-hour release-age setting in `uv.toml` and
the security constraints in `[tool.uv]` in `pyproject.toml`. Keep both files with
the committed `uv.lock` when updating dependencies.

Requires Python 3.10 or newer.

```bash
git clone https://github.com/tsilva/capture.git
cd capture
uv tool install .
```

Create `~/.capture/client_secret.json` from a Google Cloud desktop OAuth client with the Gmail API enabled, then create `~/.capture/targets.json`:

```json
{
  "home": {
    "from": "you@gmail.com",
    "to": "you@gmail.com"
  },
  "work": {
    "from": "you@gmail.com",
    "to": "work@example.com"
  }
}
```

Check both addresses first. This example sends a real email.

```bash
capture home "Buy groceries after work"
```

On first use, the CLI opens a browser OAuth flow and stores Gmail tokens in `~/.capture/token.json`.

## Local Setup

To install the Alfred workflow and helper scripts:

```bash
./install.sh
```

Run the locked validation suite before contributing:

```bash
uv sync --frozen --all-groups
uv run --frozen ruff check .
uv run --frozen pytest -q
uv build
```

The installer copies helper scripts into `~/.capture/`, installs the Alfred workflow when Alfred is present, and creates `~/.capture/config.json` interactively when it does not already exist.

## Commands

```bash
capture <target> <message>                 # send a Gmail message through a target in targets.json
./install.sh                               # install Alfred workflow helpers
./uninstall.sh                             # remove Alfred workflow helpers, keeping CLI config
uv tool uninstall capture-cli              # uninstall the CLI
```

## Notes

- The locked Certifi certificate bundle excludes the compromised emSign roots; frozen installs retain this reviewed trust store.
- Runtime config lives in `~/.capture/` on every platform.
- `client_secret.json` and `targets.json` are required before the CLI can send mail.
- `config.json` is used by the Alfred workflow and stores `notes_dir` and `repos_dir`.
- The CLI uses the Gmail compose scope and sends each captured message as both the email subject and body.
- Alfred uses the `c` keyword to list markdown note targets and the special `gmail` target.
- Markdown note capture appends text to `<notes_dir>/<note-name>.md`; new notes start with `#process`.
- Files named `git-<repo>.md` can use `<repos_dir>/<repo>/logo.png` as their Alfred icon.
- The included AutoHotkey example can bind quick capture on Windows after the CLI is installed.

## Architecture

![capture architecture diagram](../architecture.png)
