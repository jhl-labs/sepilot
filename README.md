# sepilot

Public release distribution for sepilot.

This repository intentionally does not contain the private product source tree.
It exists to publish built release artifacts from `jhl-labs/sepilotd`:

- `sepilot-linux-x64`, `sepilot-linux-arm64`
- `sepilot-windows-x64.exe`
- Windows desktop portable `.exe`
- Linux desktop `.AppImage`
- checksums and release manifest

Release builds run from GitHub Actions in this public repository. The workflow
checks out the private source repository with a short-lived GitHub App
installation token, builds artifacts, drops the token at job teardown, and
publishes only release assets here.

## Install

Linux:

```sh
curl -fsSL https://github.com/jhl-labs/sepilot/releases/latest/download/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://github.com/jhl-labs/sepilot/releases/latest/download/install.ps1 | iex
```

## Security Boundary

Release artifacts must not contain credentials, local user state, source maps,
debug dumps, `.env` files, private keys, tokens, or real user data. JavaScript
bundling, minification, obfuscation, and ASAR packaging are not treated as
secret-management boundaries.
