<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/capture/main/logo.png" alt="capture" width="512" />
  <br />
  <!-- repo-tagline:start -->
  <strong>🧠 Capture thoughts to Gmail before they become distractions ⚡</strong>
  <!-- repo-tagline:end -->
</p>

<p align="center">
  <a href="https://github.com/tsilva/capture/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/tsilva/capture/ci.yml?branch=main&amp;label=CI" alt="CI workflow status on main" /></a>
  <a href="https://github.com/tsilva/capture/releases/latest"><img src="https://img.shields.io/github/v/release/tsilva/capture?label=Release" alt="Latest GitHub release" /></a>
  <a href="https://github.com/tsilva/capture/blob/main/pyproject.toml"><img src="https://img.shields.io/badge/Python-%E2%89%A53.10-blue" alt="Python 3.10 or newer" /></a>
  <a href="https://github.com/tsilva/capture/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license" /></a>
</p>

Capture sends a short thought to a named Gmail destination. The message becomes both the subject and body. On macOS, the Alfred workflow can also append text to Markdown notes.

## Connect Gmail

Use Python 3.10 or later and uv. Create a Google desktop OAuth client with the Gmail API enabled. Save its configuration privately as `~/.capture/client_secret.json`.

```sh
git clone https://github.com/tsilva/capture.git
cd capture
uv tool install .
```

Configure `~/.capture/targets.json` and check both addresses before sending. Each `capture <target> <message>` invocation sends real email. On first use, choose the intended account in the browser. Capture stores its OAuth token in `~/.capture/token.json`.

[Target examples and Alfred setup](https://github.com/tsilva/capture/blob/main/docs/guide.md)

## License

[MIT License](https://github.com/tsilva/capture/blob/main/LICENSE).
