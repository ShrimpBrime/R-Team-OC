**R-Team OC - Current Version Click Releases to the right ------->**

The Best Radeon Tuning and Overclocking app for light weight installation and accurate temps and frequency. 
Portable Radeon tuning, live telemetry, and a personalized desktop experience.

**GPU tuning, driver control, and live telemetry for AMD Radeon on Windows.**

R-Team OC uses AMD ADLX to discover supported controls, request changes, and check what the driver reports back. Selected older Radeon adapters can use AMD ADL/Overdrive where the installed driver exposes a compatible interface.

The portable Windows build runs as a standard user with no installer, separate .NET runtime, or account required. The app has no automatic update downloads or diagnostic uploads.

[Official website](https://rteamoc.com/) · [GitHub releases](https://github.com/ShrimpBrime/R-Team-OC/releases) · [Microsoft Store](https://apps.microsoft.com/detail/9N4RLT1SQQCD) · [Community](https://www.reddit.com/r/RTeamOC/)

<img width="1440" height="880" alt="RTEAMOC_20261212_133253" src="https://github.com/user-attachments/assets/ff819f18-1421-4c1a-9811-cb1b7b756cf9" />


## Contents

- [Requirements and installation](#requirements-and-installation)
- [Tuning and profiles](#tuning-and-profiles)
- [Driver features](#driver-features)
- [Live telemetry and PMU peaks](#live-telemetry-and-pmu-peaks)
- [Nano windows and tray shortcuts](#nano-windows-and-tray-shortcuts)
- [GPU frequency load](#gpu-frequency-load)
- [Appearance, support, and privacy](#appearance-support-and-privacy)
- [Updates and release integrity](#updates-and-release-integrity)
- [License](#license)

## Requirements and installation

| Requirement | Details |
| --- | --- |
| Windows | Windows x64. The Microsoft Store package targets Windows 10 version 2004 (build 19041) and newer, including Windows 11. |
| GPU and driver | A compatible AMD Radeon GPU with an AMD graphics driver installed. The Radeon RX 9070 GRE is the primary tested card. |
| Driver features | Availability varies with the GPU, board, VBIOS, driver version, and installation type. Controls such as AFMF and Radeon Super Resolution may require the full AMD Software: Adrenalin Edition installation. |
| Legacy hardware | Selected ADL/Overdrive paths support older adapters where exposed by the driver. Legacy Radeon HD cards are outside the main compatibility target. Detection alone does not guarantee usable tuning, fan control, or every sensor. |

For the **portable release**, download the published ZIP from GitHub, extract it to a folder, and run `RTeamOC.exe`. The executable includes the .NET runtime and native AMD bridge. The **Microsoft Store** edition installs and receives updates through the Store.

On first launch, read the in-app information and let the **RTOC² Ready Check** finish. It detects the GPU and driver, records a local startup baseline, and checks for a previously interrupted tuning transaction. Startup detection is read-only. A driver change, downgrade, or recovery event can prompt another check before tuning resumes.

## Tuning and profiles

| Area | Controls exposed where supported |
| --- | --- |
| Core | Maximum GPU clock and GPU voltage. |
| Memory | VRAM frequency and driver-exposed memory timing modes. |
| Power | Power limit and TDC limit where the driver exposes them. |
| Fan | Manual fan duty, **Apply fan**, **Auto fan**, and Zero RPM where exposed. |

1. Select **Load current** to read the current driver settings and ranges.
2. Change the settings you want to test. Use **SEND** for Tuner requests and **Apply fan** for manual fan changes.
3. Wait for fresh readback. R-Team OC shows whether the requested settings persisted, were only partially confirmed, or were rejected or unverified. Driver readback confirms a reported setting. Stability still depends on your hardware and workload.
4. Monitor temperatures and behavior under load before saving a tune. Use **Auto fan** to hand fan control back to the driver or **Restore Driver Defaults** to reset supported tuning settings.

### Ten local profile slots

| Action | Result |
| --- | --- |
| Click an empty slot | Save the current Tuner controls. |
| Click a filled slot | Load and immediately apply its saved settings through the verified tuning path. |
| Right-click a slot | Overwrite the slot with the current Tuner controls. |
| Shift + right-click a slot | Clear the slot. This removes the saved profile. Use **Restore Driver Defaults** to reset the GPU. |

### Experimental requests

- **Extended power** can allow requests up to five percentage points above the driver-reported power-limit maximum on supported paths.
- **Experimental GPU voltage** can extend the request range by up to 25 mV on selected legacy configurations. With this experiment enabled, **SEND** submits the voltage request on its own. Experimental voltage values are excluded from saved profiles.

The driver may reject, clamp, or ignore an experimental request. Check fresh readback and watch cooling, power, and stability. These options use the installed driver interfaces and do not modify AMD’s driver or guarantee extra performance.

## Driver features

Open **Driver Features** from the main window. The app checks what the installed driver exposes before enabling a control.

| Category | Available controls where exposed |
| --- | --- |
| Auto tuning and presets | Auto Undervolt, Auto GPU OC, Auto Memory OC, and supported power/performance presets. |
| Frame generation, latency, and motion | AMD Fluid Motion Frames (AFMF), Radeon Anti-Lag, Radeon Boost, Radeon Chill, and Frame Rate Target Control. |
| Upscaling and image quality | Radeon Super Resolution (RSR), Radeon Image Sharpening, and anti-aliasing mode, method, and level. |
| Advanced graphics | Enhanced Sync, Morphological AA, anisotropic filtering, tessellation, and shader-cache reset. Games can stutter temporarily while shaders rebuild. |
| Smart Access Memory / Resizable BAR | The main window reports the current status and provides BIOS guidance. ReBAR is configured in firmware. |

**Not exposed** means the driver did not advertise that control. **Driver required** or **Adrenalin required** identifies a missing software dependency.

## Live telemetry and PMU peaks

The dashboard shows available readings for GPU and memory load, core and VRAM clocks, GPU voltage, VRAM usage, board power, fan RPM, and GPU, hotspot, memory-junction, and intake temperatures. Missing sensors are marked separately from valid readings.

- **Graphs** show the latest 60 samples.
- **MIN / AVG / MAX** track the session, including samples that have scrolled off the graph. **Reset peaks** starts a new statistics window. Restarting the app also starts a new session.
- **GPU PMU Peak** uses AMD PMLog GFXCLK shared memory where supported. R-Team OC requests a 10 ms sampling cadence, reports the highest observed sample in each one-second bucket, and retains the highest observed session sample until reset. The driver's actual update cadence can vary.
- **Support Export** can include a PMU summary and raw sample history with update cadence and the samples around the highest observed clock. Export after a run when you want to inspect brief peaks.

GFXCLK is the graphics frequency reported by the AMD driver. Effective clock is a different measurement and can be lower under the same workload. A PMU peak is the highest sample captured by R-Team OC. It may miss shorter transients and does not establish performance or stability.

## Nano windows and tray shortcuts

**Nano-OC** offers compact core, voltage, VRAM, power, and fan controls where available. **Nano-Thermo** is a read-only view of available temperatures and fan speed. Both windows can stay open together.

| Build 218 tray action | Result |
| --- | --- |
| Left-click | Open the main R-Team OC window. |
| Right-click | Open Nano-OC. |
| Shift + right-click | Open the full menu, including Nano-Thermo and Exit. |

Use **Appearance → Minimize to system tray** to enable tray minimization.

## GPU frequency load

**Generate Peak Freq** opens the **GPU Load** card. Choose **512, 1024, 2048, 4096, or 8192 triangles per batch**, then select **Run Render** to start the separate Direct3D 9 window. The default is **2048**, which submits **4,194,304 triangles per frame**. All five settings use **2,048 draw calls per frame**. Submitted geometry describes the requested workload, and completed throughput is not measured.

Use the load to observe driver-reported boost behavior under repeatable conditions. A larger batch can produce a lower boost clock. The renderer runs uncapped, leaves your tuning settings alone, and produces no benchmark score or stability verdict. Watch temperature and power while it runs.

Press **Esc** or click **X** in the renderer to stop it. Minimizing the renderer pauses the load. Close it before launching a different batch size. Exiting R-Team OC also stops the renderer.

## Appearance, support, and privacy

- **Appearance** lets you use the built-in Obsidian background or a custom image, adjust background dimming, and save the look locally. **Reset RTOC Preferences** restores the built-in appearance and recenters the main window while preserving profiles and GPU driver settings.
- **Capture** saves a screenshot for documenting the app or reporting a visual issue.
- **Support Center** includes Help, Info, Support, Updates, the EULA, and third-party notices.
- **Support Export** creates a local diagnostic ZIP under **Desktop → R-Team OC → Exports**. Depending on what is available, it can include GPU and driver details, tuning results, telemetry and PMU history, profiles, startup and recovery state, and update information. Feedback notes and a screenshot can be included.

If you report a problem, include the GPU model, driver version, driver installation type, affected control, requested values, verification result, and steps to reproduce it. For frequency-load reports, include the triangle setting, run time, temperatures, and any effective-clock readings you recorded. After an interrupted tuning operation, export before clearing recovery information.

Preferences, profiles, recovery information, and extracted components are stored in your Windows user account. Review diagnostic ZIPs before sharing and share them privately where possible. R-Team OC does not upload them automatically.

## Updates and release integrity

For a portable update, exit R-Team OC from the tray, then extract the new release into your portable app folder. **Support → Updates** shows the current version and checks any local `update-manifest.json` and package staged under `%LOCALAPPDATA%\RTeamOC\Updates`. It checks that the staged version is newer and the package matches its SHA-256 before reporting **Update Ready**. The app does not replace its running executable or install a portable update in the background. Store installations update through the Microsoft Store.

Public release executables use Azure code signing. R-Team OC checks the SHA-256 of its bundled native bridge before running driver commands and verifies the embedded renderer before launching it. To verify a download manually in PowerShell, use `Get-FileHash -Algorithm SHA256 .\RTeamOC.build.218.zip` or run it against the extracted `RTeamOC.exe`.

### Build 218 portable release checksums

| File | SHA-256 |
| --- | --- |
| `RTeamOC.build.218.zip` | `8198514AFB4D4E67EA2D75CFC269664775EE76FBC06B33A153F0E8EDAFB7DEA9` |
| `RTeamOC.exe` | `469FA0E1767D95F9DE2805BC00BB801B904EA89D00BB42226A27F3FF4F1ACC79` |

## Related tools

- [SB SSD Temps](https://github.com/ShrimpBrime/SB-SSD-Temps-Releases) — Free Windows utility for monitoring SSD and NVMe temperatures, thermal history, and live read/write activity.
- [SB Stability Tracker](https://github.com/ShrimpBrime/Stability-Tracker) — Windows stability diagnostics, hardware telemetry, and frame-time analysis.

## License

R-Team OC is proprietary software. See the included **EULA** and **Third-Party Notices** for usage terms and the applicable AMD SDK and platform notices.

AMD and Radeon are trademarks of Advanced Micro Devices, Inc. R-Team OC is independently developed and is not affiliated with or endorsed by AMD.

## Support development

If you find this tool useful, you can [make an optional donation via PayPal](https://paypal.me/ShrimpBrime) to support continued development across the ShrimpBrime app fleet.
