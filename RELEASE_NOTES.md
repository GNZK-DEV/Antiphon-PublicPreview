# Antiphon Public Preview 0.1.1 — Linux (x64 + arm64)

**Release channel:** Public Preview (free)
**Application version:** 0.1.0-dev (Linux)
**Platforms:** Linux x86-64 and Linux arm64, self-contained (no .NET installation required)
**Releases / tags:** `v0.1.1-linux-x64`, `v0.1.1-linux-arm64`, `v0.1.1-preview` (combined)

**About the version numbers:** `v0.1.1` is the label of the Linux release. The application inside reports version `0.1.0-dev`, and the package file names use that number.

## Package update, 30 December 2026

The Linux packages were repacked: corrected `README-LINUX.md` for each architecture, licence, preview terms and third-party notices added, checksums updated. **The program files are unchanged.** If you downloaded a package earlier, its old checksum no longer matches the file published here.

## Downloads

| Platform | Release tag | Package |
|---|---|---|
| Linux x86-64 (Intel/AMD) | `v0.1.1-linux-x64` | `Antiphon-Host-0.1.0-dev-linux-x64.tar.gz` |
| Linux arm64 (Raspberry Pi 4/5, ARM servers) | `v0.1.1-linux-arm64` | `Antiphon-Host-0.1.0-dev-linux-arm64.tar.gz` |
| Linux x64 + arm64 (combined) | `v0.1.1-preview` | both packages |

Each package ships with a `.sha256` checksum file. Verify before running:

```bash
sha256sum -c Antiphon-Host-0.1.0-dev-linux-x64.tar.gz.sha256
```

## What's new in this build

### Native Linux client (WPF → Avalonia 1:1 port)
The Windows WPF application has been ported to **Avalonia** so Antiphon runs natively on Linux with the same
functions and layout. The Linux client covers:

- **Testbed canvas** — draggable workspace tiles for connected devices, with `RESET LAYOUT` and per-tile actions
  (pin, group / ungroup, open, remove).
- **Test Cases editor** — full scenario list, editing, validation and accelerators.
- **Devices** — ADB discovery plus wireless (Wi-Fi) ADB pairing with saved device aliases, rescan and open-device.
- **Inspector** — device port status, structured SIM card view and a continuous radio monitor, with
  detach / dock into a separate window.
- **Run** — execution queue, single-device runs, run status and live event log with copy / collapse / auto-scroll.
- **Results** — results browser with configurable columns, comparisons and export.
- **Metrics** — metrics workspace with chart export.
- **Scenarios** — scenario library and builder, add-to-queue.
- **Agents** — a dedicated **AGENTS** screen for the station-operator view.
- **Global accelerators** and shell behaviours matching the WPF original.

### Local MCP server — "Antiphon station operator"
A local, stdio JSON-RPC **MCP server** (no network port) exposes Antiphon to AI clients as a station operator,
with **10 tools**: `get_station_state`, `list_devices`, `list_scenarios`, `validate_scenario`, `run_scenario`,
`get_run_status`, `cancel_run`, `list_results`, `get_result`, `export_result`.
State-changing tools are blocked while the station is stopped by a human. Configure with `./Antiphon.Host mcp info`.

### Agents screen + human STOP
A dominant **STOP** control is always available from the app bar, and the operator can stop everything from the
CLI with `./Antiphon.Host stop --all`, then release with `./Antiphon.Host override release --human`.
CALL approvals and per-device queues remain explicit.

### Canvas fits the window width (no clipping)
Workspace tiles no longer overlap and are laid out to the **visible width** of the canvas: a single unified grid
rule plus fit-to-viewport sizing, with horizontal scrolling disabled and a `RESET LAYOUT` action that resumes
auto-fit.

### Adaptive app bar (fix)
The top bar now **reflows with the window** instead of clipping:

- On wide windows (≥ 1680 px) the bar stays a single row: brand, workspace tabs, then the status/action cluster.
- Below 1680 px the **workspace tabs move to their own full-width second row**; the brand and the action cluster
  (CAPTURE, SETTINGS, INSPECTOR, READY, **STOP**) stay on the first row.
- Below 1260 px the brand subtitle hides and the tabs become compact, so the bar keeps fitting.
- **STOP is always fully visible and never cut off**, including on small laptop screens (~1230 px).

## What is inside

- **`Antiphon.Host`** — headless CLI and local MCP station operator (stdio JSON-RPC, no network port).
- **`Antiphon.Avalonia.App`** — graphical client (Avalonia, Linux).
- 5 YAML scenario templates (`templates/*.yaml`), `README-LINUX.md`, `docs/LINUX-MCP.md`, `build-info.json`.
- `LICENSE.md`, `PREVIEW_TERMS.md` and `THIRD_PARTY_NOTICES.md`.

## Quick start

Run this in the folder that holds both downloaded files:

```bash
sha256sum -c Antiphon-Host-0.1.0-dev-linux-x64.tar.gz.sha256
tar -xzf Antiphon-Host-0.1.0-dev-linux-x64.tar.gz
cd Antiphon-Host-0.1.0-dev-linux-x64

./Antiphon.Avalonia.App          # graphical client
./Antiphon.Host help             # CLI help
./Antiphon.Host mcp info         # MCP configuration for AI clients
```

## Free Public Preview limits

- Maximum **two distinct physical devices** per session (M1 and M2).
- Maximum **two hours of active Night Run execution** per session; paused time is excluded.
- Unlimited separate sessions.
- No subscription, trial countdown, license key or activation.

The compiled Public Preview channel enforces the device and active-time limits. M3/M4 Device Lanes, Network
Recovery, Reboot Recovery and unqualified Device Lanes operations are not included.

## Verification (this build)

- Tests: **369/369** in both product modes (Public Preview and Developer).
- **Real Linux x86-64** (.NET 10.0.12 runtime): **PASS** — `Antiphon 0.1.0-dev+linux-x64`; MCP `mcp info`
  (10 tools, station `READY`); `validate templates/01-browsing.yaml` → `VALID`; graphical client rendered at
  1230×735 (Xwayland `:0`) with the adaptive two-row app bar (STOP not clipped).
- **Cross-Windows validation**, both architectures: SHA-256 sidecars OK, 5 templates, apphosts `0755`,
  `build-info.json` (`mode=PrivatePreview`, `releaseChannel=PublicPreview`, 10 MCP tools), adaptive-app-bar markers
  present in the x64 and arm64 `Antiphon.Avalonia.App.dll`.
- Honest limitations: **arm64 was validated statically only** (no arm64 Linux host available); the graphical client
  was captured on the X11/Xwayland backend (not native Wayland).
- Validation logs are attached to each release: `VALIDATION-cross-windows.log`, `VALIDATION-linux-runtime-x64.log`.

## Checksums (SHA-256)

```
x64   : dfdfe807652ed707253ffdb6299daa10927fa3d17c6690ca8c4794c9c829938d  Antiphon-Host-0.1.0-dev-linux-x64.tar.gz
arm64 : 4f5d0cb91daf7fb6085b4ade2ec027a6cab385069bb33c130e26de05cf50b364  Antiphon-Host-0.1.0-dev-linux-arm64.tar.gz
```

## License

Antiphon Public Preview is proprietary freeware, not an open-source release. Its source code is not publicly
distributed. Free use is limited to personal or internal testing and evaluation.

Pre-release build.

---

# Antiphon Public Preview 0.1.0 — Windows

**Release channel:** Public Preview  
**Application version:** 0.1.0-preview  
**Platform:** Windows x64, self-contained  
**Installer:** `Antiphon-PublicPreview-0.1.0-preview-x64-Setup.exe`  
**SHA-256:** `4833222759858cd641d31d6f00c0a0371cdb7907f0ffc19a29ce726b8b1327fe`

## What is included

- Classic Sequential Night Run.
- Device Lanes for verified M1/M2 with independent per-device queues and shared CALL.
- Browsing, Streaming and coordinated MO/MT CALL workflows.
- Safe Pause / Resume / STOP with same-device verification and cleanup evidence.
- Results, timelines, metrics where available, logs and local diagnostics.
- Editable YAML testcases and five installed starters.
- First Run Experience with Preview Terms acceptance and local environment readiness.

Browsing starter defaults to Wikipedia, BBC, CNN and Reuters in order with `visitsPerLoop: 4`, so each URL is visited once per logical loop. Streaming defaults to the official Kapitan Bomba channel live route; broadcast availability and actual playback are not guaranteed. The Universal CALL starter intentionally contains a placeholder that must be replaced with an authorized destination.

## Public Preview limits

- Maximum two distinct physical devices per session (M1 and M2).
- Maximum two hours of active Night Run execution per session; paused time is excluded.
- Unlimited separate sessions.
- No subscription, trial countdown, license key or activation.

The compiled Public Preview channel enforces the device and active-time limits. M3/M4 Device Lanes, Network Recovery, Reboot Recovery and unqualified Device Lanes operations are not included.

## Windows prerequisites

- Windows x64 supported by .NET 10/WPF.
- Android Platform Tools/ADB installed separately; it is not bundled.
- A compatible device USB driver.
- Authorized Android devices with developer options and USB debugging enabled.
- Authorized test numbers, SIMs, accounts, URLs and network environments.

## Install

1. Download the installer from the GitHub Release.
2. Verify its SHA-256 against `checksums/SHA256SUMS.txt`.
3. Run the per-user installer. It creates Start Menu shortcuts for the application and the manual.
4. Keep or choose the Scripts directory. Existing user YAML is never overwritten; missing starters are created.
5. Launch Antiphon, complete First Run and verify **Settings → About**.

The installer preserves user settings, scripts and Results outside the application directory during upgrade and uninstall.

## Known limitations

- The installer is **unsigned**. Windows SmartScreen may warn. Verify the SHA-256; do not disable security protections to bypass a warning.
- Clean-machine, multi-DPI, Defender and broad hardware-matrix acceptance are incomplete.
- Device Lanes is limited to verified M1/M2. Data Connectivity and Network Toggle are Classic-only and not Device Lanes-qualified.
- Network Recovery, Reboot Recovery, M3/M4 Device Lanes and unsupported custom operations are outside Public Preview.
- CALL KPI values remain unavailable; unavailable measurements are not reported as zero.
- Browsing acceptance means Android accepted the navigation command, not that a page loaded.
- Streaming may fail if the live broadcast is offline, the YouTube handler is absent or connectivity is unsuitable.

## License and notices

Antiphon Public Preview is proprietary freeware, not an open-source release. Its source code is not publicly distributed. Free use is limited to personal or internal testing and evaluation. Third-party components remain subject to their respective licenses; see `THIRD_PARTY_NOTICES.md`. Preview Terms version 0.1.0 are included in the installer and public documentation.

## Promotional video

A 73.813-second 1080p H.264/AAC promotional video is attached to the GitHub Release. It is not committed to the repository. Inline README playback may require a GitHub user-attachment URL.

## Feedback

Use the GitHub issue tracker or email **contact@gnzk.dev**. Include the build/channel, exact action and sanitized evidence. Do not include real phone numbers, credentials or private device data.
