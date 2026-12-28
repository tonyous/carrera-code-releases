# Carrera Code release feed

Installer-only release feed for Carrera Code. Source stays private.

The Carrera Code desktop app checks `manifest.json` on the `main` branch
through the GitHub Contents API (`api.github.com`) and downloads the matching
release asset from this repository's GitHub Releases. No Anthropic or Claude
servers are contacted.

## manifest.json schema

```json
{
  "version": "x.y.z",
  "releasedAt": "2026-12-28T00:00:00Z",
  "format": "tar.gz",
  "asset": {
    "url": "https://github.com/tonyous/carrera-code-releases/releases/download/vx.y.z/carrera-code-x.y.z.tar.gz",
    "sha256": "<64 lowercase hex>",
    "size": 0
  },
  "notes": "What changed."
}
```

- `version` must be `major.minor.patch`; the app updates only when the feed
  version is greater than its installed `VERSION`.
- `asset.sha256` and `asset.size` are verified before extraction.
- The archive extracts at its top level (`carrera-gui`, `VERSION`,
  `app/resources/app.asar`, ...).
- The updater waits for the running app to exit, swaps the install directory
  with a backup + rollback, relaunches the new version, and keeps user data in
  `~/.config/carrera-gui/Claude-3p` untouched.
