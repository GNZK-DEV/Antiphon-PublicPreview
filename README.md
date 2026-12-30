<p align="center">
  <img src="media/antiphon-header.png" alt="Antiphon — Mobile Test Bench" width="100%" />
</p>

[![android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/topics/android)
  [![mobile-testing](https://img.shields.io/badge/Mobile%20testing-0277BD?style=flat-square)](https://github.com/topics/mobile-testing)
  [![windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/topics/windows)
  [![linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://github.com/topics/linux)

Antiphon is an independently built desktop application for real-device Android test automation, available for **Windows (WPF)** and **Linux (Avalonia)**. It is created and maintained by one developer, Mateusz Gałązka (GNZ).

The name comes from the Ancient Greek **ἀντίφωνος · antíphōnos** — “sounding in response.” Independent devices, coordinated execution.

## Watch Antiphon in Action

https://github.com/user-attachments/assets/f6307c38-7d98-46d1-93a1-812855785e54

## Download

### Windows x64

The Windows x64 installer and its SHA-256 checksum are attached to the GitHub Release for **v0.1.0-preview**.

- Installer: `Antiphon-PublicPreview-0.1.0-preview-x64-Setup.exe`
- Checksums: [checksums/SHA256SUMS.txt](checksums/SHA256SUMS.txt)
- User manual: [docs/Antiphon_Public_Preview_User_Manual.pdf](docs/Antiphon_Public_Preview_User_Manual.pdf)
- Release notes: [RELEASE_NOTES.md](RELEASE_NOTES.md)

The installer is currently **unsigned**. Windows SmartScreen may show a warning. Verify the published SHA-256 before installing; do not disable Windows security protections.

### Linux x64 and arm64

Self-contained packages for Linux — no .NET installation is required. Each release ships with a `.sha256` checksum file and validation logs.

Both packages are in one release: **[v0.1.1-preview](https://github.com/GNZK-DEV/Antiphon-PublicPreview/releases/tag/v0.1.1-preview)**.

| Platform | Package |
|---|---|
| Linux x86-64 (Intel/AMD) | [Antiphon-Host-0.1.0-dev-linux-x64.tar.gz](https://github.com/GNZK-DEV/Antiphon-PublicPreview/releases/download/v0.1.1-preview/Antiphon-Host-0.1.0-dev-linux-x64.tar.gz) |
| Linux arm64 (for example Raspberry Pi 4/5) | [Antiphon-Host-0.1.0-dev-linux-arm64.tar.gz](https://github.com/GNZK-DEV/Antiphon-PublicPreview/releases/download/v0.1.1-preview/Antiphon-Host-0.1.0-dev-linux-arm64.tar.gz) |

`v0.1.1` is the release label. The application inside reports version `0.1.0-dev`. The releases `v0.1.1-linux-x64` and `v0.1.1-linux-arm64` hold the same files, one architecture each.

SHA-256:

```
x64   : dfdfe807652ed707253ffdb6299daa10927fa3d17c6690ca8c4794c9c829938d
arm64 : 4f5d0cb91daf7fb6085b4ade2ec027a6cab385069bb33c130e26de05cf50b364
```

Validation logs (`VALIDATION-cross-windows.log`, `VALIDATION-linux-runtime-x64.log`) are attached to the Linux releases.

Quick start. Run this in the folder that holds both downloaded files:

```bash
sha256sum -c Antiphon-Host-0.1.0-dev-linux-x64.tar.gz.sha256
tar -xzf Antiphon-Host-0.1.0-dev-linux-x64.tar.gz
cd Antiphon-Host-0.1.0-dev-linux-x64

./Antiphon.Avalonia.App          # graphical client
./Antiphon.Host help             # CLI help
./Antiphon.Host mcp info         # MCP configuration for AI clients
```

On arm64, replace `x64` with `arm64` in the file names. The x64 build was started on a real Linux computer. The arm64 package was checked statically only.

The full Linux/ARM release notes are in [RELEASE_NOTES.md](RELEASE_NOTES.md).

## What it does

- **Editable YAML test scenarios** — create, validate, save and queue repeatable test definitions.
- **Browsing and Streaming workflows** — run bounded browsing sequences or launch approved streaming content on a device.
- **Coordinated MO/MT CALL** — one shared call across two explicitly assigned phones, with MO and MT roles.
- **M1/M2 Device Lanes** — independent per-device queues with a shared CALL rendezvous.
- **Classic Night Run** — ordered, sequential repetition with explicit iteration and deadline policies.
- **Safe Pause / Resume / STOP** — wait for a safe device boundary, verify the same physical device on resume, and keep STOP dominant.
- **Results, timelines and logs** — inspect persisted execution evidence, attempts, cleanup state and local diagnostics.
- **Five editable starter templates** — Browsing, Streaming, Universal CALL, Data Connectivity and Network Toggle.
- **Native Linux client (Avalonia)** — the Windows WPF client ported 1:1 to Avalonia so Antiphon runs natively on Linux with the same functions and layout: Testbed canvas with draggable workspace tiles, Test Cases editor, Devices (ADB + wireless ADB), Inspector (port status, SIM card, continuous radio monitor, detach/dock), Run queue with live event log, Results browser, Metrics workspace, Scenarios and the **Agents** screen.
- **Local MCP server (Linux packages only for now)** — a stdio JSON-RPC **MCP "station operator"** (no network port) exposing **10 tools**: `get_station_state`, `list_devices`, `list_scenarios`, `validate_scenario`, `run_scenario`, `get_run_status`, `cancel_run`, `list_results`, `get_result`, `export_result`. State-changing tools are blocked while the station is stopped by a human.
- **Agents screen + human STOP** — a dedicated **Agents** view plus a dominant **STOP** that is always reachable, both from the app bar and from the CLI (`Antiphon.Host stop --all`, then `Antiphon.Host override release --human`).
- **Adaptive app bar** — the top bar reflows with the window instead of clipping: below **1680 px** the workspace tabs move to their own full-width second row, and **STOP stays fully visible and is never cut off**; below **1260 px** the brand subtitle hides and the tabs become compact.
- **Width-fit canvas** — workspace tiles no longer overlap and are laid out to the visible width of the window.

## Free Public Preview limits

- Maximum **two distinct physical devices** per session (M1 and M2).
- Maximum **two hours of active Night Run execution** per session. Paused time is excluded.
- Unlimited separate sessions, with **no subscription, trial countdown, license key or activation**.
- The compiled Public Preview channel enforces the limits. Developer settings cannot remove them.
- Device Lanes is limited to verified M1/M2. M3/M4 Device Lanes, Network Recovery, Reboot Recovery and unqualified Device Lanes operations are not part of the preview.
- CALL KPI values remain unavailable; no modem values are fabricated.
- The full build is not distributed in this repository. It is released privately on request through the contact form on the [project site](https://gnzk.dev/antiphon/).


## Requirements

### Windows

- **Windows x64** with a desktop supported by .NET 10 and WPF.
- **Android Platform Tools / ADB** — not bundled. Install it separately and make it available to Antiphon.
- A compatible **USB driver** for the target Android device.
- Android devices with developer options and USB debugging enabled, unlocked and authorized.
- Authorized SIMs, phone numbers, accounts, URLs and network environments for your testcases.

### Linux

- **Linux x86-64 or Linux arm64 (AArch64)**. The packages are **self-contained and include the .NET 10 runtime** — no separate .NET installation is required.
- **Android Platform Tools / ADB** — not bundled. Install it separately (for example your distribution's `android-tools` / `platform-tools` package) and make it available to Antiphon on `PATH`.
- Android devices with developer options and USB debugging enabled, unlocked and authorized (USB or wireless ADB).
- Authorized SIMs, phone numbers, accounts, URLs and network environments for your testcases.

Both the Windows and the Linux builds are self-contained and include their .NET runtime. **Linux x64 and arm64 are available now** as self-contained packages; no .NET installation is required.

## Installation

### Windows

1. Download the installer from the GitHub Release and verify its SHA-256.
2. Run the per-user installer. It installs under `%LOCALAPPDATA%\Programs\Antiphon Public Preview`.
3. Keep or choose the Scripts directory. Existing user-edited YAML files are never overwritten; starters are created only when missing.
4. Launch Antiphon from the Start Menu, complete First Run setup, and verify the channel and version in **Settings → About**.
5. Install and point Antiphon at Android Platform Tools/ADB if it is not already detected.

### Linux

1. Download the tarball for your architecture from the release above and verify its SHA-256.
2. Extract it and run `./Antiphon.Avalonia.App` for the graphical client, or `./Antiphon.Host help` for the CLI.
3. Install Android Platform Tools/ADB separately and make it available on `PATH` if it is not already detected.

Settings, scripts, Results and logs remain outside the application directory and are preserved by upgrade and uninstall.

## Privacy

The application does not include telemetry, analytics or advertising, does not require an account and does not automatically upload local settings, scripts, Results or diagnostics. Execution evidence stays local. Testcases can contact third-party websites or streaming services according to their own terms and privacy policies. Review local evidence for device identifiers, numbers, URLs and paths before sharing it.

## Documentation and notices

- [User manual](docs/Antiphon_Public_Preview_User_Manual.pdf)
- [Preview Terms](docs/PREVIEW_TERMS.md) — version 0.1.0
- Third-party notices: [Windows](THIRD_PARTY_NOTICES.md), [Linux](THIRD_PARTY_NOTICES-LINUX.md)
- [License](LICENSE.md)

The public repository is a **distribution repository**, not the application source repository. Application source code and internal development history are not published.

## Media

### Product walkthrough

![Antiphon Public Preview walkthrough: opening the Operations Hub, validating a Streaming YAML test, queueing it, viewing Night Run, and inspecting local Results timeline and logs](media/demo-workflow.gif)

15-second walkthrough captured in **Antiphon Public Preview 0.1.0-preview** on Windows. No physical device was connected during capture; the clip shows YAML validation, queueing a Streaming starter, Night Run readiness and local Results history.

### Interface screenshots

Captured in **Antiphon Public Preview 0.1.0-preview** on Windows x64. Device-specific details in the Results views are redacted.

| | |
|---|---|
| ![Operations Hub showing device readiness, execution queue, activity summary and recent results](media/main-operations-hub.png) **Operations Hub** — device readiness, execution queue, activity summary and recent results at a glance. | ![Test case editor showing a Streaming test validated as YAML](media/testcases-yaml.png) **Test case editor** — editable YAML scenario with validation status. |
| ![Classic Night Run with a queued Streaming test and schedule controls](media/night-run.png) **Night Run** — ordered collection, count and deadline limits, and retry policy. | ![Results timeline showing persisted execution events](media/results-timeline.png) **Results timeline** — persisted execution events and attempt history. |
| ![Results logs with persisted structured log entries](media/results-logs.png) **Results logs** — structured local logs for an archived execution. | ![First-run welcome screen introducing the workspace setup steps](media/first-run-welcome.png) **First run** — welcome screen shown before workspace setup. |

## Feedback

Use the GitHub issue tracker or email **contact@gnzk.dev** with the build/channel, exact action and sanitized evidence. Do not include real phone numbers, credentials or private device data.

---

**Created by Mateusz Gałązka · GNZ**  
© 2026 Mateusz Gałązka. All rights reserved.
