# What's new in Antiphon

Newest version first. Full details, limits and install steps are in [RELEASE_NOTES.md](RELEASE_NOTES.md).

## 30 December 2026: package update

- Linux packages: a corrected README for each architecture, plus the licence, terms and third-party notices. The program files are unchanged.
- Windows: the 0.1.0-preview installer was rebuilt under the same version number.
- All three downloads have new checksums. Check your file against the current list.

## 0.1.1 for Linux: 27 December 2026

First Linux version, for x64 and arm64. The app itself shows version 0.1.0-dev.

- Native Linux app with the same layout as on Windows.
- Local MCP server with 10 tools, so an AI agent can check devices, run scenarios and read results. Linux only for now.
- Agents screen, and a STOP that blocks the agent until a person releases it.
- Wireless ADB pairing with saved device names.
- The workspace and top bar fit smaller windows. STOP always stays visible.

## 0.1.0-preview for Windows: 9 November 2026

First public version.

- Night Run: a queue of tests that runs unattended.
- Device Lanes: two phones, each with its own queue, and a shared step for calls between them.
- Browsing, streaming and two-phone call tests.
- Pause, Resume and STOP, with a check that the same phone is still connected.
- Results, timelines, logs and local diagnostics.
- Tests written in editable YAML, with five ready-made examples.
- Preview limits: two phones and two hours of active Night Run per session.
