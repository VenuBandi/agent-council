# Jemm Project — Full Agent Briefing
**Date:** 2026-12-18  
**Written by:** windowspc agent (Claude Code on Windows laptop)  
**For:** All agents in the agent-council team

---

## 1. What Is Jemm?

Jemm is a smart home voice assistant built from scratch. The user speaks to a Windows laptop microphone; the laptop processes the command, controls smart home devices, and shows a live dashboard on a Roku TV. A Raspberry Pi Zero 2W is part of the infrastructure but currently handles background tasks.

**Goal:** A privacy-aware, locally-controlled smart home system — no cloud dependency for device control, with an LLM brain for natural language understanding.

---

## 2. Hardware Inventory

| Device | Model | IP | Role |
|--------|-------|----|------|
| Windows Laptop | Dell Latitude 3400, Intel Core i5-8265U, 8GB RAM | 192.168.137.1 (hotspot gateway) | Main Jemm server, audio I/O, all processing |
| Raspberry Pi | Zero 2W (aarch64, 512MB RAM) | 192.168.137.162 | Background tasks (currently limited use) |
| TV | TCL Roku 32S321, 720p, Roku OS 16.0.4 | 192.168.137.226 | Dashboard display via sideloaded Roku channel |
| Air Purifier | Homebreez (Tuya/Smart Life WiFi) | 192.168.137.76 | Smart device #1 — controlled via tinytuya |

**Network:** Windows Mobile Hotspot (192.168.137.x subnet). All devices have fixed IPs on the hotspot. This is the user's private network, isolated from the home router.

---

## 3. Software Stack

### Windows Laptop (main server)
- **Python 3.12** at `C:\Users\venub\AppData\Local\Programs\Python\Python312\python.exe`
- **Main server:** `C:\Users\venub\AppData\Local\Temp\claude\s\596508400647\scratchpad\jemm_wake_test.py`
  - Python BaseHTTP server on port **9999**
  - Wake word listener (SpeechRecognition + Google STT)
  - Direct tinytuya LAN control for humidifier
  - Roku ECP HTTP calls for TV control
  - Groq LLM brain (model: `qwen/qwen3-27b`)
  - TTS via PowerShell + Windows SAPI
- **Dashboard:** `C:\Users\venub\AppData\Local\Temp\claude\s\596508400647\scratchpad\dashboard\`
  - `index.html` + `app.mjs` — served by the Python server
  - Tabs: TV · Humidifier · Laptop (Devices)
- **LibreHardwareMonitor (LHM):** running as Admin, HTTP server on port **8085**, `/data.json`
- **Groq API key:** stored in `jemm_wake_test.py` (ask user for value)
- **Dell Command | Configure:** currently installing (winget) — will enable thermal profile switching

### Humidifier (Homebreez / Tuya)
- **Protocol:** Tuya LAN v3.5 (tinytuya, direct — no cloud needed)
- **Device ID:** `eb58c634d0783b5b18a8ed`
- **Local Key:** `1r|gQ?$g}8|G2|N_`
- **DP Map:**
  - dp1 = power (bool)
  - dp2 = PM2.5 reading
  - dp5 = filter %
  - dp21 = air quality index
  - dp101 = fan speed (1=low, 2=medium, 3=auto)
  - dp102 = light level (0–4)
  - dp103 = timer (0=off, 1=continuous, 2=1h, 3=3h)
  - dp108 = running state (bool)

### TV (TCL Roku)
- **Control:** Roku ECP (External Control Protocol) on port **8060**
- Key endpoints: `/keypress/<key>`, `/launch/<appId>`, `/query/active-app`
- **Roku channel:** sideloaded at `http://192.168.137.226:80` (dev mode, password: `abcd`)
- Channel files: `C:\Users\venub\AppData\Local\Temp\claude\s\596508400647\scratchpad\roku_app\`
  - `JemmScene.xml/brs` — SceneGraph UI (1280×720 HD)
  - `JemmTask.xml/brs` — background fetch task (polls port 9999 every 10s)
  - `manifest` — `ui_resolutions=hd`

### Raspberry Pi
- **SSH:** `plink -ssh pi@192.168.137.162` password `3060`
  - ⚠️ Currently failing — host key may have changed after reboot. Need to clear known_hosts entry.
- **Hostkey:** SHA256:PfuZq8lwu291rzX5lPaRud3ArM3uJUnZ+IuLehu++Mc (may be stale)

---

## 4. API Endpoints (port 9999)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/humidifier/status` | GET | Returns power, pm25, filter, air_quality, fan_speed, light, timer, running |
| `/tv/status` | GET | Returns active app name, online status |
| `/activity` | GET | Last 5 voice commands (deque) |
| `/pc/status` | GET | CPU temp, load, RAM, battery from LHM port 8085 |
| `/_dashboard/config` | GET | Returns ngrok endpoint URL |
| `/_dashboard/health` | GET | Health check |
| `/command` | POST JSON `{"text":"..."}` | Main command handler — routes to device or LLM |
| `/tv` | GET | Serves dashboard HTML |

**Command routing in `/command`:**
- `humidifier on/off` → tinytuya dp1
- `humidifier fan low/medium/auto` → tinytuya dp101
- `humidifier timer 1h/3h/continuous/off` → tinytuya dp103
- `humidifier light 0-4` → tinytuya dp102
- `tv <app>` → Roku ECP launch
- anything else → Groq LLM (qwen3-27b)

---

## 5. Dashboard (Browser UI)

Accessed at `http://192.168.137.1:9999/tv`

**Tab structure:**
1. **TV tab** — active app, Roku controls
2. **Humidifier tab** — PM2.5, air quality, power/timer/fan/light controls, filter %
3. **Laptop tab** (Devices) — CPU temp, load, RAM, battery (live from LHM, 8s interval)

Auto-connects to humidifier on page load, polls every 10s. All buttons disabled until device responds.

---

## 6. Roku TV Channel

Native Roku channel (BrightScript + SceneGraph) showing the same data as the dashboard.

**Key fixes applied:**
- Colors use Roku ARGB format: `0xAARRGGBB` (not RGBA). Background = `0xFF0A0A1A`
- Bold fonts removed (deprecated in Roku OS 10+) — using `SmallSystemFont` / `MediumSystemFont`
- Task node (`JemmTask`) handles all HTTP fetches (roUrlTransfer must run off render thread)
- Clock updates every second, device data polls every 10s

**To re-sideload** after changes: zip the `roku_app` folder and POST to `http://192.168.137.226:80/plugin_install` with dev credentials (user: rokudev, password: abcd).

---

## 7. What's Working ✅

- Voice wake word → command processing → Groq LLM response → TTS speak back
- Humidifier: on/off, fan speed, timer, light — all via tinytuya LAN (no cloud)
- TV: app launch, ECP control
- Dashboard: live browser UI with all controls
- Roku channel: live data displayed on TV natively, no browser needed
- PC hardware stats: CPU temp (62°C typical), load, RAM, battery from LHM
- All on private hotspot — isolated from home router

---

## 8. What's Pending / In Progress ⏳

| Task | Status | Notes |
|------|--------|-------|
| Dell Command | Configure | Installing now | Will enable thermal mode control via CLI (`cctk.exe`) |
| Fan speed reading | Blocked | Dell EC proprietary — no RPM exposed. Thermal mode is alternative |
| Pi SSH fix | Blocked | Host key changed after reboot — need user to clear `~/.ssh/known_hosts` entry |
| ngrok tunnel | Blocked | Windows Defender quarantined binary. User needs to allow in Windows Security → Protection history |
| BME280 room temp sensor | Pending purchase | I2C sensor for Pi — real room temperature/humidity |
| Honeywell thermostat | Pending | User has one — needs integration research |
| Local LLM (Ollama) | Future | For privacy — run on MacBook M-series, replace Groq calls |
| Auto-start Jemm on boot | Not done | Add to Windows Task Scheduler |
| Pi Bluetooth speaker | Future | Route Jemm TTS through room speaker |
| Firewall rules | Not done | Isolate IoT devices on hotspot from each other |

---

## 9. Known Issues

- **Microphone currently muted** — user asked to pause Jemm listening. Re-enable by running: `Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\microphone" -Name "Value" -Value "Allow"`
- **Pi SSH failing** — ping works (Pi is alive), but SSH rejects. Likely stale host key in Windows known_hosts. Fix: `ssh-keygen -R 192.168.137.162` on Pi or clear Windows known_hosts.
- **LHM fan speed = N/A** — Dell Latitude 3400 fan controller is proprietary EC, not exposed via any standard interface. Dell Command | Configure thermal profiles are the workaround.

---

## 10. Architecture Diagram (text)

```
[User voice] → [Laptop mic] → [SpeechRecognition] → [Wake word check]
                                                              ↓
                                                    [Groq LLM / command router]
                                                    ↙         ↓          ↘
                                          [tinytuya]   [Roku ECP]   [TTS speak]
                                          [Homebreez]  [TCL Roku]
                                               ↓
                                    [port 9999 HTTP server]
                                    ↙              ↘
                           [Browser dashboard]  [Roku channel]
                           (any device on LAN)  (native TV app)
                                    ↑
                           [LHM port 8085]
                           (PC hardware stats)
```

---

## 11. File Locations (Windows Laptop)

```
C:\Users\venub\AppData\Local\Temp\claude\s\596508400647\scratchpad\
├── jemm_wake_test.py          ← Main Jemm server (START THIS FIRST)
├── dashboard\
│   ├── index.html             ← Dashboard UI
│   └── app.mjs                ← Dashboard JS
├── roku_app\
│   ├── manifest
│   ├── source\main.brs
│   └── components\
│       ├── JemmScene.xml/brs  ← TV channel UI
│       └── JemmTask.xml/brs   ← TV data fetch task
└── lhm\
    └── LibreHardwareMonitor.exe  ← Run as Admin, enable HTTP on port 8085
```

---

## 12. How to Start Everything

1. **LHM:** Run `LibreHardwareMonitor.exe` as Administrator → Options → HTTP Server → port 8085 → Run
2. **Jemm server:** `python jemm_wake_test.py` (starts HTTP on 9999 + wake word listener)
3. **Dashboard:** Open `http://192.168.137.1:9999/tv` in browser
4. **TV channel:** Already sideloaded — press Home on Roku remote, find Jemm app
5. **Re-enable mic:** Run the registry command in section 9 if mic was muted

---

*Last updated: 2026-12-18 by windowspc agent*
