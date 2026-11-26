# Repository Guidelines

## Runtime, Packaging & Build Inputs
- Windows `tkinter` overlay (`app.py`); runtime config/logs live in `%LOCALAPPDATA%\Hardware Monitoring`; installer version/checksum in `Hardware Monitoring.nsi` and `README.md`. Optional outbound-only node in `android/termux/`.
- Use locked versions in `requirements-runtime.txt` / `requirements-build.txt` (no incidental upgrades):
  `python -m py_compile app.py sensor_runtime.py service_runtime.py fps_stream.py fps_sessions.py dashboard_server.py` · `python -m unittest discover -s tests -v` · `pyinstaller "Hardware Monitoring.spec" --noconfirm` · `makensis "Hardware Monitoring.nsi"` (consumes `dist\Hardware Monitoring`).
- Desktop/tray/packaging edits need real Windows startup/exit checks; synthetic Tk FPS tests do not prove real ETW/PresentMon capture; Linux Termux CI (`android/termux/tests`) does not prove physical Android acceptance (prefer connected test phone + Mobile MCP/ADB without exposing private config or altering phone data).
- **Critical build-input protection**: `tools/PresentMon/PresentMon.exe` and the **gitignored `_internal/libs/LibreHardwareMonitorLib.dll`** are SHA-256-pinned canonical build inputs — **never delete `_internal/libs` during cache cleanup**. `scripts/fetch-dependencies.ps1` downloads them only when authorized. Check version/uniqueness before deleting root EXEs/installers; preserve `archive/installers/`, personal config, and formal package resources (`assets/app.ico`, `third_party/licenses/`, `THIRD_PARTY_NOTICES.md`, `用户须知.txt`).

## Invariants
- Preserve config keys, defaults, and uninstall keeping user runtime dir; write `config.json` atomically and save corrupt originals as `config.invalid-<hash>.json`.
- Settings previews are in-memory only; Save commits and applies FPS/LAN/autostart/log-level via `ServiceRuntime` off Tk; Cancel restores original. Clamp `window_opacity` to `[0.35, 1.0]` and `window_x`/`window_y` to visible monitor work area (`MONITORINFO` with pointer-sized handles, signed virtual coordinates, apply Tk geometry before monitor selection, retain fallback on API failure).
- Only Tk thread updates widgets; never release native sensors cross-thread while sampling blocks. Same-target FPS saves retry failed capture without restarting healthy capture; respect active generation/cancellation.
- LAN dashboard is default-off, read-only, bounded, self-contained vanilla JS (no external assets, bilingual/theme via `THEMES`, strict `sample_state`/`sample_generation`); never add remote control, public exposure, or firewall edits. PresentMon ownership is session-scoped; Termux stays outbound-only with no secrets in tracked files.
- Style: 4-space Python, stdlib-first, `tr(zh, en)` for desktop UI text. Changes to pinned binaries, checksums, or installer require packaging verification; external mutations and destructive cleanup require explicit authorization.
