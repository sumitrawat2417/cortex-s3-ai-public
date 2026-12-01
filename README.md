# ⚡ Cortex S3 AI — Autonomous Multimodal AI Smartwatch

![Platform](https://img.shields.io/badge/Platform-ESP32--S3-orange.svg)
![Hardware](https://img.shields.io/badge/Board-XIAO_ESP32--S3_Sense-3b82f6.svg)
![OS](https://img.shields.io/badge/Firmware-Cortex_OS_v3.0-0ea5e9.svg)
![Display](https://img.shields.io/badge/Display-ST7789_240x240_IPS-green.svg)
![AI](https://img.shields.io/badge/AI-Whisper_|_Llama_3.3_|_Vision-purple.svg)
![Framerate](https://img.shields.io/badge/UI-60_FPS_Double_Buffered-blue.svg)
![Companion](https://img.shields.io/badge/Companion-CorLink_Web_BLE_5.0-6366f1.svg)
![Status](https://img.shields.io/badge/Status-Confidential_%26_Proprietary-red.svg)

**[Watch Hardware Demo Video](https://drive.google.com/file/d/1skNatZr5sLwUapD8Ce8F6Iqmj88R_yZZ/view?usp=sharing)** · **[Launch CorLink Companion App](https://sumitrawat2417.github.io/corlink-public/)**

> **"What if your smartwatch wasn’t just a passive notification screen, but an autonomous edge-AI companion that can see your surroundings, transcribe and summarize your meetings, control your smart home, and act as a wireless PC pointer with a wave of your hand?"**

**Cortex S3 AI** is a ground-up wearable hardware platform and embedded operating system (**Cortex OS v3.0**) powered by a dual-core 240 MHz ESP32-S3 processor with 8 MB Octal PSRAM, an onboard camera, digital PDM microphone, 6-axis IMU, high-speed 240×240 IPS display, and 4 capacitive bezel pads. Built to run standalone on the wrist or pair seamlessly with the browser-based **CorLink** companion app over Bluetooth 5.0 LE, it combines a tear-free 60 FPS embedded interface with multimodal AI, spatial PC control, security utilities, and daily wellness tools — with **zero vendor lock-in and zero mandatory subscriptions**.

<div align="center">

<img src="assets/cortex_watch_3d.gif" alt="Cortex S3 AI Animated 3D Watch Model" width="460" />

*Live 3D Watch Digital Twin — **[Drag & Rotate Interactively in CorLink](https://sumitrawat2417.github.io/corlink-public/)***

<br />

| Breadboard Prototype Model | Compact Perfboard Wearable Layout |
| :---: | :---: |
| <img src="assets/model_img.png" alt="Cortex S3 AI Breadboard Prototype Model" width="380" /> | <img src="assets/perfboard_model.png" alt="Cortex S3 AI Compact Perfboard Wearable Model" width="380" /> |
| *Full bench breadboard 3D layout (XIAO ESP32-S3 Sense + OV2640, ST7789 IPS, 4 inputs, MPU-6050)* | *Compact perfboard watch layout with corner bezel controls, IPS display, camera & IMU* |

</div>

---

## 📸 Live Demo & Real Hardware Photos

> **Demo Video:** **[Watch Cortex S3 AI in Action (Google Drive)](https://drive.google.com/file/d/1skNatZr5sLwUapD8Ce8F6Iqmj88R_yZZ/view?usp=sharing)**

<div align="center">

| Live Watchface & Camera Module | On-Device 3D Smartwatch Twin & IMU |
| :---: | :---: |
| <img src="assets/watchface_closeup.jpeg" alt="Cortex S3 AI Live Watchface Hardware Photo" width="360" /> | <img src="assets/hardware_imu_twin.jpeg" alt="Cortex S3 AI On-Device 3D Smartwatch Twin and IMU Telemetry" width="360" /> |
| *XIAO ESP32-S3 Sense + OV2640 next to live Pikachu Watchface & Weather UI* | *Real-time 6-axis IMU orientation rendering on the 240×240 IPS display* |

<br />

<img src="assets/hardware_full_build.jpeg" alt="Cortex S3 AI Full Breadboard Hardware Prototype" width="740" />

*Complete bench prototype uniting the ESP32-S3 Sense core, OV2640 camera, ST7789 IPS display, and MPU-6050 IMU.*

</div>

---

## 🛠️ Hardware Specifications & External Wiring

### Hardware At a Glance

| Subsystem | Specification | Purpose |
| :--- | :--- | :--- |
| **Compute Core** | Seeed Studio XIAO ESP32-S3 Sense (Dual-Core LX7 @ 240 MHz, 8 MB PSRAM, 8 MB Flash) | Runs 60 FPS UI rendering alongside isolated sensor, audio, camera & BLE tasks |
| **Display** | 1.3-inch ST7789 Full-Color IPS TFT (`240×240`, RGB565) | Double-buffered graphics, live camera preview, AI cards & 16 dynamic dials |
| **Camera** | Omnivision OV2640 (`240×240` live preview / `640×480` VGA JPEG) | Viewfinder, Look & Ask visual reasoning & local biometric Face ID |
| **Microphone** | Knowles Digital PDM MEMS Microphone | Voice Chat, audio memos & smart Voice Activity Detection (VAD) |
| **Motion Sensor** | TDK InvenSense MPU-6050 (6-Axis Gyroscope + Accelerometer) | Zero-drift Air Mouse, wrist gestures, pedometer & 3D Digital Twin |
| **Touch Interface** | 4× Capacitive Bezel Pads | Button-free tap, hold, long-hold & combo shortcuts with adaptive calibration |
| **Wireless Radio** | Bluetooth 5.0 LE & Wi-Fi 4 (`802.11 b/g/n`) | CorLink Web Bluetooth sync & composite BLE HID mouse/keyboard control |
| **Power & Standby** | Rechargeable Li-Po Battery + RTC Deep Sleep | Flicker-free PWM backlight control, configurable sleep timeouts & Battery Saver |

### External Wiring Overview

All external peripherals connect cleanly across the XIAO ESP32-S3 header pins, while the **OV2640 Camera** and **Digital PDM Microphone** interface internally through the high-density **Sense Expansion Board** connector with zero external jumper wiring:

| Module | Signal / Pad | XIAO Pin | ESP32-S3 GPIO | Bus / Role |
| :--- | :--- | :---: | :---: | :--- |
| **ST7789 IPS Display** | `SCK` (Clock) | **D8** | `GPIO 7` | High-speed SPI Display Bus |
| **ST7789 IPS Display** | `MOSI / SDA` (Data) | **D10** | `GPIO 9` | High-speed SPI Pixel Stream |
| **ST7789 IPS Display** | `DC` (Data / Command) | **D2** | `GPIO 3` | Display Command / Data Select |
| **ST7789 IPS Display** | `RES / RST` (Reset) | **D3** | `GPIO 4` | Hardware Reset |
| **ST7789 IPS Display** | `BLK` (Backlight) | **D9** | `GPIO 8` | PWM Brightness Dimming + Sleep Clamp |
| **MPU-6050 6-Axis IMU** | `SDA` (I2C Data) | **D6** | `GPIO 43` | I2C Motion Bus |
| **MPU-6050 6-Axis IMU** | `SCL` (I2C Clock) | **D7** | `GPIO 44` | I2C Motion Bus |
| **Touch Bezel (Top-Right)** | `SELECT` / Action / Wake | **D0** | `GPIO 1` | Capacitive Channel & Deep-Sleep Wake |
| **Touch Bezel (Top-Left)** | `BACK` / Cancel / Exit | **D1** | `GPIO 2` | Capacitive Touch Channel |
| **Touch Bezel (Bottom-Left)** | `LEFT` / Up / Prev | **D4** | `GPIO 5` | Capacitive Touch Channel |
| **Touch Bezel (Bottom-Right)** | `RIGHT` / Down / Next | **D5** | `GPIO 6` | Capacitive Touch Channel |
| **Power Supply** | `VCC / GND / BAT+ / BAT-` | Power Pins | — | Shared `3.3V` peripheral rail & underside Li-Po terminals |
| **Sense Expansion Module** | OV2640 Camera & PDM Mic | Internal Header | Internal | Factory board-to-board interface (zero external wires) |

---

## 🧠 High-Level System Architecture

**Cortex S3 AI** uses a dual-core asymmetric design coupled with 8 MB Octal PSRAM so UI animations always run smoothly at **60 FPS** without stalling audio capture, camera frames, or Bluetooth communication — while offloading heavy cloud AI and long-term configuration storage to **CorLink** over low-power BLE 5.0:

```mermaid
flowchart LR
    subgraph Hardware ["1. Wearable Hardware (XIAO ESP32-S3 Sense)"]
        direction TB
        Sensors["OV2640 Camera · PDM Mic · MPU-6050 IMU · 4× Touch Pads"]
        Screen["ST7789 240×240 IPS Display"]
        Memory["Dual-Core 240 MHz + 8 MB Octal PSRAM"]
    end

    subgraph WatchOS ["2. Cortex OS v3.0 (Dual-Core Split)"]
        direction TB
        Core1["Core 1: UI & Interaction<br/>Non-blocking 60 FPS UI & Transitions<br/>16 Dial Shaders & Double-Buffer Render<br/>Adaptive Touch & Global Overlays"]
        Core0["Core 0: Sensors, Media & Radio<br/>Lock-Free Mic Capture & Camera Preview<br/>Gesture Engine & Step Tracking<br/>Bluetooth 5.0 LE & HID Control"]
    end

    subgraph Ecosystem ["3. CorLink & AI Ecosystem"]
        direction TB
        CorLink["CorLink Browser PWA (Web Bluetooth)<br/>Runs 100% Client-Side (No Backend)<br/>3D Twin, Spatial Radar, Smart Home<br/>Vault, Alarms, Health, Weather & Companion"]
        CloudAI["AI Inference (User API Key)<br/>Whisper Speech-to-Text<br/>Llama 3.3 Conversational Reasoning<br/>Multimodal Vision Understanding"]
    end

    Sensors --> Core0
    Core1 --> Screen
    Core0 <--> Core1
    WatchOS <-->|"Bluetooth 5.0 LE"| CorLink
    CorLink <-->|"HTTPS (Optional AI Mode)"| CloudAI
```

---

## 🔄 Key Operational Workflows

### 1. Multimodal AI Workflow (Voice Chat, Look & Ask & Summarizer)

```mermaid
flowchart LR
    Trigger["Wrist Trigger<br/>Tap SELECT or Hold Camera Frame"] --> Capture["Core 0 Sensor Capture<br/>Voice Chat: PDM Audio + VAD Auto-Stop<br/>Look & Ask: Frozen Snapshot + Question<br/>Summarizer: Continuous Audio Chunks"]
    Capture -->|"Low-Power BLE Stream"| CorLinkHub["CorLink Browser Runtime<br/>Audio Conditioning & Assembly<br/>Whisper Transcription + AI / Vision Model"]
    CorLinkHub -->|"Paginated Reply over BLE"| WatchCard["On-Watch Response Card<br/>Scrollable Text Cards + Alert Chime"]
```

* **Zero Watch Thermal Drain:** The watch never burns battery running heavy Wi-Fi TLS or large neural networks locally — CorLink acts as a secure browser relay between your watch sensors and your chosen AI provider.
* **Standalone Resilience:** Core watch features — timekeeping, alarms, Face ID unlock, AST Calculator, Focus Pomodoro, Health schedules, BLE Air Mouse, PIN Vault Auto-Type, Macro Deck, QR codes, and Virtual Pet — work cleanly even when offline from the internet.

### 2. Two-Way Watch ↔ CorLink Ecosystem Sync
1. **Instant Connect Sync:** Pairing in CorLink automatically synchronizes accurate date/time (`12H/24H`), local temperature and weather conditions, display brightness/timeout preferences, and companion status.
2. **Real-Time Two-Way Control:**
   * Toggle **Smart Home** devices from either the watch UI or CorLink's interactive cutaway house model with live confirmation updates on both screens.
   * Trigger **Find My Watch** from CorLink (with visual strobe + proximity distance) or tap **Find My Phone** from QuickNav on the watch to ring your connected phone.
   * Open **3D Digital Twin** on the watch to stream live 6-axis wrist motion directly onto CorLink's interactive 3D watch model and Spatial Radar HUD.

---

## 📈 Evolution Across Generations

| Capability | Cortex Watch v1 | Cortex Watch v2 | **Cortex S3 AI (Current)** |
| :--- | :---: | :---: | :--- |
| **Platform** | ESP32 Classic | ESP32-S3 SuperMini | **XIAO ESP32-S3 Sense + MPU-6050** |
| **Memory** | 520 KB SRAM | 512 KB SRAM / 2 MB PSRAM | **512 KB SRAM / 8 MB Octal PSRAM / 8 MB Flash** |
| **UI Engine** | Basic SPI | 60 FPS State Machine | **60 FPS Double-Buffered Cortex OS v3.0 (16 Dials)** |
| **Vision & Voice** | — | — | **OV2640 Live Viewfinder, Look & Ask, PDM Whisper AI & Summarizer** |
| **Motion & Spatial** | — | — | **Zero-Drift BLE Air Mouse, Pedometer, Wrist Gestures & 3D Twin** |
| **Companion Link** | Basic Serial/BT | Limited BLE | **Full CorLink Web BLE 5.0 Console (Smart Home, Radar, Vault, Weather, Health)** |

---

## 🎛️ Navigation, Bezel Pads & Motion Gestures

Cortex S3 AI replaces mechanical buttons with **4 adaptive capacitive bezel touch pads** (`BACK`, `SELECT`, `LEFT`, `RIGHT`) plus a 6-axis inertial gesture engine:

* **Everyday Navigation:** **LEFT / RIGHT** scroll apps, cards, and sliders; **SELECT** confirms or starts actions; **BACK** returns or cancels. Adaptive baseline tracking keeps touch sensitivity reliable across indoor, outdoor showcase, and USB-grounded conditions.
* **System-Wide Pad Combos:**
  * **`LEFT + RIGHT`** — **Teleport Home** cleanly from any app straight to the watchface.
  * **`BACK + SELECT`** — **Screen Lock / Unlock** to prevent accidental touches in transit.
  * **`RIGHT + SELECT` (Hold)** — **Power Menu** for Sleep, Reboot, or Power Off.
* **QuickNav Control Center:** Swipe down to access 6 quick tiles — **Brightness** (hold for Battery Saver), **Bluetooth** (hold for pairing passkey), **Flashlight**, **Find My Phone**, **Focus Mode**, and **Settings**.
* **6-Axis Wrist Gestures:** **Raise-to-Wake** smoothly fades up the display as you lift your wrist, **Flick-to-Dismiss** clears alerts or silences ringing alarms, and **Twist-to-Skip** advances the active music track.

---

## ⌚ Built-In Watch Apps (`Cortex OS v3.0`)

Cortex OS ships with **20+ integrated on-watch apps and utilities**, rendered at 60 FPS with non-blocking state transitions:

### 🎙️ Multimodal AI Studio
* **Voice Chat Assistant:** Push-to-talk + smart Voice Activity Detection (auto-stops after 1.2s of silence) captures clean PDM speech and displays concise, paginated AI answer cards directly on the `240×240` screen.
* **Look & Ask Visual AI:** Streams a live `240×240` OV2640 camera viewfinder; tap to freeze a high-clarity snapshot, speak a question about what you're looking at (translating text, identifying components, solving equations, or inspecting circuits), and read the visual analysis right on your wrist.
* **AI Meeting & Voice Summarizer:** Captures fixed 8 kHz audio with a live 60 FPS waveform and continuous background BLE packet streaming for long recordings, generating full transcripts plus structured 3-bullet executive summaries pushed back to the watch.

### 🌈 Watchface, Personalization & Companion
* **Smart Watchface & 16 Themes:** Bold digital time, date, battery status, Bluetooth indicator, live weather temperature synced from CorLink, and **16 dynamic shader & tactical dials** (*OLED Dark*, *Synthwave Grid*, *Aurora Borealis*, *Pulse Ring*, *Neon Peaks*, *Starfield*, *Matrix Rain*, *Radar*, *Hexagon Grid*, *Retro Sunset*, *Nebula Purple*, *Stealth Dark*, *Emerald Terminal*, *Cyber Amber*, *Crimson Core*, and *Arctic Ice*).
* **Interactive Pikachu & Pokéball Watchface Companion:** Animated watchface buddy synced with CorLink (`Come Out` / `Push in Pokeball`), automatically resting inside its Pokéball when Battery Saver is enabled.
* **Dual-Style App Carousel:** Switch anytime between an arched **3D Rotary** launcher and a smooth horizontal **Cover Flow** carousel by holding `SELECT`.
* **Buddy Virtual Pet:** Dedicated Tamagotchi-style companion simulation with Feed, Pet, Play, and Nap actions across 8 expressive mood states driven by hunger, energy, and affection timers.

### 🖱️ Spatial Control, Smart Home & Biometrics
* **Zero-Drift BLE Air Mouse:** Turns wrist tilts into wireless PC, Mac, or Smart TV cursor movement with widescreen acceleration, smooth filtering, and an automatic stillness lock so the cursor stays completely stationary at rest; bezel pads map to Left Click, Right Click, and Scroll.
* **Smart Home Control:** Dedicated on-wrist toggle cards for **Living Light**, **Ceiling Fan**, **Bedroom Light**, and **Smart AC**, synchronized bidirectionally with CorLink's live cutaway house model.
* **Biometric Face ID:** Fast on-device camera facial detection for instant hands-free watchface unlock with zero cloud upload of face imagery.
* **On-Device 3D Smartwatch Twin:** Live wireframe orientation display visualizing Pitch, Roll, and G-force on the watch while optionally streaming attitude telemetry to CorLink.

### 🔐 Security, Health & Everyday Productivity
* **PIN-Locked Password Vault & BLE Auto-Type:** Store up to 10 credentials behind a 4-digit master PIN and stream selected usernames/passwords directly into a paired computer's login prompt over Bluetooth HID.
* **Macro Deck & Media Remote:** Trigger desktop hotkeys, media playback controls, phone actions (Lock, Unlock, Home, Back, Mute), app shortcuts, and presentation slide controls from the wrist.
* **Clock Suite:** Up to 10 persistent alarms with snooze/dismiss and CorLink sync, millisecond lap **Stopwatch**, and a background circular countdown **Timer** that alerts across any app.
* **Health & Wellness Engine:** Configurable **Hydration** intervals (`Off`, `10s Test`, `30m`–`3h`), **4 Meal Schedules**, up to **5 Medication Reminders**, and a 60-second **Mindfulness Breathing** coach.
* **Focus Mode:** Full-screen Pomodoro timer with accidental-exit hold protection.
* **Calculator (AST Parser):** Recursive-descent math engine supporting full expressions, parentheses, powers (`**`), and operator precedence via a tactile keypad.
* **My QRs Wallet:** Stores up to 10 scannable QR cards (UPI payment, Wi-Fi login, GitHub, URLs) with glare compensation for reliable camera scanning.
* **Notifications, Calendar, Flashlight & About:** Grouped phone notifications drawer, leap-year monthly Calendar, 100% white-screen Flashlight mode, Brightness slider, and hardware/memory diagnostics.

---

## 📱 CorLink Companion Web App

**[CorLink](https://sumitrawat2417.github.io/corlink-public/)** is a serverless Progressive Web App built with React 19 + Web Bluetooth (BLE 5.0) for desktop and Android Chromium browsers. **Everything runs locally on your device (`localStorage`)** — no cloud backend, account login, or tracking servers.

| CorLink Module | What It Adds to the Watch |
| :--- | :--- |
| **Wearable Hub Dashboard** | Live connection pill, battery & RSSI telemetry, `12H/24H` clock toggle, auto time sync, PWM screen brightness (`10%–100%`), sleep timeout (`15s / 30s / 60s / Always-On`), 6 curated dial presets, Battery Saver toggle, and live local Weather & Temperature sync |
| **Pikachu Watchface Companion** | Official sprite stage with contextual capture/release button synced instantaneously with the watchface |
| **Interactive Smart Home Cutaway** | Isometric SVG home visualization with live lighting glow, spinning fan animation, AC status, and two-way pop-up alerts whenever toggled from either watch or app |
| **Spatial Radar HUD & 3D Twin** | Calibrated `2m / 5m / 10m` polar radar & room map with RSSI distance estimation and compass heading, alongside an interactive 3D watch digital twin mirroring live wrist motion |
| **Find My Watch & Find My Phone** | Bidirectional sonar locator with estimated RSSI distance, host sonar chimes, and visual strobe alerts on the watch |
| **Multimodal AI Router & History** | Routes Watch Voice Chat, Look & Ask snapshots, and 8 kHz meeting chunks through Groq Whisper (with audio DC-offset/gain conditioning) and Llama 3.3 / Vision models, plus local history logs & audio upload |
| **Vault, QR, Alarms & Health Sync** | Full CRUD managers with a 16-character password generator, vector SVG QR creator, repeat-day alarms, and health reminder synchronization straight to watch storage |

---

## 🔒 Proprietary & Confidential Notice

**Cortex S3 AI** is a proprietary research, engineering, and wearable product project by **[Sumit Rawat](https://github.com/sumitrawat2417)**.

> **CONFIDENTIALITY NOTICE:**
> This repository serves strictly as an informational overview and public project showcase. **All source code, firmware architecture internals, low-level communication protocols, hardware schematics, PCB layouts, and CAD models are strictly confidential and proprietary.** No source code, schematics, or firmware binaries are published or licensed for public distribution or reverse engineering.
>
> **Copyright © 2026 Sumit Rawat. All Rights Reserved.**
