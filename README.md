<p align="center">
  <img src="readme-cover.svg" width="100%" alt="Hardware Monitoring — A live sensor trace at the center of a processor and its pins." />
</p>

<h1 align="center">Hardware Monitoring</h1>

<p align="center">
  <strong>Know what your PC is doing — and whether the reading is fresh.</strong><br />
  A lightweight Windows overlay for live hardware metrics, game FPS, and an optional read-only LAN view.
</p>

<p align="center">
  <a href="https://github.com/seiya058904/Hardware-Monitoring/releases/latest"><strong>Download v1.0.17 (Windows x64)</strong></a>
  &nbsp;·&nbsp; <a href="#at-a-glance">Metrics</a>
  &nbsp;·&nbsp; <a href="#get-started">Install</a>
  &nbsp;·&nbsp; <a href="#on-another-screen">LAN dashboard</a>
  &nbsp;·&nbsp; <a href="#for-developers">Developers</a>
</p>

<p align="center"><sub>Windows x64 · English / 简体中文 UI · LibreHardwareMonitor + PresentMon · Local config &amp; logs</sub></p>

<p align="center">
  <img width="740" alt="Hardware Monitoring — original project overview" src="https://github.com/user-attachments/assets/11b6ff6b-830c-418a-89f9-98d1758eaa25" />
</p>

---

Hardware Monitoring keeps essential numbers within reach without turning your desktop into an analytics suite. When a sensor fails or goes stale, the app flags its sampling state instead of showing an old value or fake zero.

<a id="at-a-glance"></a>
## Metrics & sampling health

| Area | Examples |
| :--- | :--- |
| Processor & graphics | CPU/GPU load, temperatures, clocks, power, fans, VRAM where supported |
| Memory & system | RAM usage, memory frequency, battery status, supported sensors |
| Game performance | FPS, 1% Low, selectable target process |
| Storage & network | Disk activity, network throughput, latency, available SSD temperature |

Availability depends on hardware, drivers, permissions, and capture tools. The sampling pipeline distinguishes four states:

| State | Meaning |
| :--- | :--- |
| `ok` | Fresh readings available |
| `degraded` | Updated data available, though one or more sources reported issues |
| `stale` | Last sample is too old to treat as current |
| `unavailable` | No reliable reading available |

<a id="get-started"></a>
## Download & install

- **Current release:** [v1.0.17](https://github.com/seiya058904/Hardware-Monitoring/releases/tag/v1.0.17) — [HardwareMonitoring_Setup_v1.0.17.exe](https://github.com/seiya058904/Hardware-Monitoring/releases/download/v1.0.17/HardwareMonitoring_Setup_v1.0.17.exe)
- **Platform:** Windows x64 (exercised on Windows 11 with an AMD Radeon RX 7900 XT; minimum Windows version and broad GPU compatibility have not been established).
- **Sensors:** Vary by hardware and driver; NVIDIA fallback sampling uses `nvidia-smi` when present.
- **Data location:** `%LOCALAPPDATA%\Hardware Monitoring` (preserved across ordinary uninstalls).

The installer may request administrator approval and is **not code-signed**—Windows SmartScreen may show an Unknown Publisher prompt. Compare its hash against the checksum asset on the official release page before running:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\path\to\HardwareMonitoring_Setup_v1.0.17.exe'
```

Choose visible metrics, order, compact mode, opacity, theme, and refresh rate; click **Save** to commit or **Cancel** to discard an in-memory preview.

<a id="on-another-screen"></a>
## On another screen (optional LAN view)

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img width="100%" alt="Hardware Monitoring — desktop overlay screenshot" src="https://github.com/user-attachments/assets/8b3a7b37-8b3b-4df3-8617-d46968ff386f" /><br />
      <sub>Desktop overlay</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img width="100%" alt="Hardware Monitoring — Settings window screenshot" src="https://github.com/user-attachments/assets/bc32c3e2-4bfd-4ec3-b402-3ca316fc8b86" /><br />
      <sub>Settings window</sub>
    </td>
  </tr>
</table>

<sub>Windows overlay and Settings captures. A LAN dashboard screenshot is not included yet.</sub>

1. Open **Advanced Settings** and explicitly enable the **LAN dashboard** (off by default).
2. Connect the viewing device to the same trusted private network and open the displayed URL (default port `8765`).

Routes are strictly read-only (`GET /`, `GET /api/metrics`, `GET /healthz`) with English/Simplified Chinese and light/dark display options—no remote PC control or file access.

> [!WARNING]
> **Private networks only.** The optional LAN server has **no authentication** and must not be exposed to the public internet, port-forwards, or public tunnels. The app never edits firewall or router rules.

An optional outbound-only [Termux monitoring node](android/termux/README.md) can check the Windows dashboard and configured targets from Android without opening any incoming port on the phone.

<a id="for-developers"></a>
<details>
<summary><strong>For developers — source layout, verification &amp; packaging</strong></summary>

Built with **Python / Tkinter**, **LibreHardwareMonitor**, and **PresentMon**.

| Path | Purpose |
| :--- | :--- |
| [`app.py`](app.py) | Windows overlay, settings, tray, and dashboard integration |
| [`sensor_runtime.py`](sensor_runtime.py) | Sampling pipeline and freshness reporting |
| [`fps_stream.py`](fps_stream.py) · [`fps_sessions.py`](fps_sessions.py) | Frame capture and active session ownership |
| [`service_runtime.py`](service_runtime.py) | Background service changes without blocking Tk |
| [`dashboard_server.py`](dashboard_server.py) | Bounded LAN request handling and shutdown |
| [`android/termux/`](android/termux/) | Optional outbound-only Android monitoring node |
| [`tests/`](tests/) | Core, desktop, sampling, and installer regressions |

```powershell
python -m pip install -r requirements-runtime.txt
python app.py
python -m unittest discover -s tests -v
```

Pinned PresentMon and LibreHardwareMonitor inputs are SHA-256 verified via [`scripts/fetch-dependencies.ps1`](scripts/fetch-dependencies.ps1) when network acquisition is explicitly intended. Packaging uses PyInstaller and NSIS:

```powershell
python -m pip install -r requirements-build.txt
pyinstaller "Hardware Monitoring.spec" --noconfirm
makensis "Hardware Monitoring.nsi"
```

CI runs Python syntax, Windows core tests, and Linux Termux contracts; those checks do not prove physical Android behavior, multi-monitor scenarios, or ETW/FPS capture on every GPU.

Docs: [Engineering upgrade](docs/engineering-upgrade-1.0.13.md) · [Release audit](docs/release-audit-1.0.13.md) · [Repository guidelines](AGENTS.md)

</details>

## Rights & notices

Hardware Monitoring is an observation tool, not professional hardware diagnostics. Third-party licenses and provenance live in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) and [`third_party/licenses/`](third_party/licenses/). No project-wide open-source license has been declared.
