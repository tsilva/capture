<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/capture/main/logo.png" alt="capture" width="512" />
  <br />
  <!-- repo-tagline:start -->
  <strong>🧠 Capture thoughts to Gmail before they become distractions ⚡</strong>
  <!-- repo-tagline:end -->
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
