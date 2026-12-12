# Changelog

All notable changes to `tutdub-mcp` (CLI + MCP server) are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/); versions
are tagged `vX.Y.Z` and released through GitHub Actions.

## 1.1.0 — 2026-12-12

### Added

- **Multi-voice mode** on the `upload_media` MCP tool
  (`options.multiVoiceMode`): every detected speaker keeps their own
  voice — **on by default**, matching the web app. Pass `false` to dub the
  whole upload with a single voice (the dominant speaker when there are
  several). Upload-time only, like in the web UI.
- **Processing option flags for `tutdub-mcp upload`**, with defaults that
  match the web app. Flags that are not passed stay unset, so the
  server/web defaults apply untouched:
  - `--scenario "TEXT"` — guide the translation (Pro/Business)
  - `--single-voice` / `--multi-voice` — control multi-voice mode
  - `--no-clean`, `--no-clone`, `--no-remove-noise`, `--no-email` —
    switch off filler removal, voice cloning, noise reduction or the
    completion email (positive forms `--clean` etc. also work)
  - `--adapt-video` — adapt the video timeline (Pro/Business)
  - `--no-adapt-audio-timeline` — stretch phrases to the source timeline
    and background music instead of keeping their natural pace

### Changed

- Releases now publish the MCP server manifest (`server.json`) to the
  **MCP Registry** via GitHub Actions OIDC, alongside the npm package and
  the standalone binaries.

## 1.0.2 — 2026-11-25

### Added

- MCP Registry metadata (`mcpName`, `server.json`) so the server can be
  discovered in registry clients.

## 1.0.1 — 2026-11-24

### Changed

- Release pipeline moved to GitHub Actions with **npm Trusted Publishing**
  (OIDC — no repository secrets); every `v*` tag now publishes the npm
  package and attaches the standalone binaries (Windows, Linux, macOS
  x64 + arm64) with `sha256sums.txt` to the GitHub Release.

## 1.0.0 — 2026-11-24

### Added

- Initial release: CLI + MCP server for uploading, dubbing, transcribing
  and downloading TutDub results (video and audio), browser-based sign-in
  (`tutdub-mcp login`), `.env` configuration, and self-contained
  standalone binaries.
