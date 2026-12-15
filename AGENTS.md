# Hardware Monitoring

- Build with the locked runtime/build requirements. Preserve the installer version and README checksum together. Runtime configuration lives under `%LOCALAPPDATA%\Hardware Monitoring`.
- Verify desktop startup/exit on Windows and FPS via real ETW/PresentMon capture. Termux CI cannot establish Android device acceptance.
- `tools/PresentMon/PresentMon.exe` and the **gitignored `_internal/libs/LibreHardwareMonitorLib.dll`** are SHA-256-pinned canonical build inputs — **never delete `_internal/libs` during cache cleanup**. `scripts/fetch-dependencies.ps1` downloads them only when authorized. Check installer identity before cleanup. Protect `archive/installers/`, config, icons, licenses and notices.

## Invariants
- Preserve config keys, defaults, and uninstall keeping user runtime dir; write `config.json` atomically and save corrupt originals as `config.invalid-<hash>.json`.
- Settings previews are in-memory only; Save commits and applies FPS/LAN/autostart/log-level via `ServiceRuntime` off Tk; Cancel restores original. Apply Tk geometry before selecting a monitor. Keep opacity within 0.35–1.0 and clamp to the work area with signed coordinates, pointer-sized handles and an API failure fallback.
- Only Tk thread updates widgets; never release native sensors cross-thread while sampling blocks. Same-target FPS saves retry failed capture without restarting healthy capture; respect active generation/cancellation.
- LAN dashboard is default-off, read-only, bounded, self-contained vanilla JS (no external assets, bilingual/theme via `THEMES`, strict `sample_state`/`sample_generation`); never add remote control, public exposure, or firewall edits. PresentMon ownership is session-scoped; Termux stays outbound-only with no secrets in tracked files.
- Use `tr(zh, en)` for desktop UI text. Changes to pinned binaries, checksums, or installer require packaging verification.
