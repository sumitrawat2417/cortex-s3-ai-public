# ⚡ Cortex S3 AI — Autonomous Multimodal AI Smartwatch

![Platform](https://img.shields.io/badge/Platform-ESP32--S3-orange.svg)
![OS](https://img.shields.io/badge/Firmware-Cortex_OS_v3.0-0ea5e9.svg)
![Display](https://img.shields.io/badge/Display-ST7789_240x240_IPS-green.svg)
![AI](https://img.shields.io/badge/AI-Whisper_|_Llama_3.3_|_Vision-purple.svg)
![Framerate](https://img.shields.io/badge/UI-60_FPS_Double_Buffered-blue.svg)
![Companion](https://img.shields.io/badge/Companion-CorLink_Web_BLE_5.0-6366f1.svg)
![Status](https://img.shields.io/badge/Status-Confidential_%26_Proprietary-red.svg)

**[Watch Hardware Demo Video](https://drive.google.com/file/d/1skNatZr5sLwUapD8Ce8F6Iqmj88R_yZZ/view?usp=sharing)** · **[Launch CorLink Companion App](https://sumitrawat2417.github.io/corlink-public/)**

> **"What if your smartwatch wasn’t just a passive notification screen, but an autonomous edge-AI companion that can see your surroundings, transcribe and summarize your meetings, control your smart home, and act as a wireless PC pointer with a wave of your hand?"**

**Cortex S3 AI** is a ground-up wearable hardware platform and embedded operating system (**Cortex OS v3.0**) built around a dual-core 240 MHz ESP32-S3 processor with 8 MB Octal PSRAM, an onboard camera, digital PDM microphone, 6-axis IMU, high-speed 240×240 IPS display, and 4 capacitive bezel pads. Designed to work standalone on the wrist or paired seamlessly with the **CorLink** browser companion app over Bluetooth 5.0 LE, it brings fluid 60 FPS embedded graphics together with multimodal voice, vision, spatial pointer control, security utilities, and wellness tracking — with **zero vendor lock-in and zero mandatory subscriptions**.

<div align="center">

<img src="assets/model_img.png" alt="Cortex S3 AI Hardware Prototype Model" width="760" />

*3D hardware prototype layout featuring the Seeed Studio XIAO ESP32-S3 Sense & OV2640 camera, 1.3-inch 240×240 ST7789 IPS display, 4 control inputs, and MPU-6050 6-axis IMU.*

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

## 🛠️ Hardware At a Glance

| Subsystem | Specification | Purpose |
| :--- | :--- | :--- |
| **Compute Core** | XIAO ESP32-S3 Sense (Dual-Core LX7 @ 240 MHz, 8 MB PSRAM, 8 MB Flash) | Separates 60 FPS graphics rendering from sensor, audio, camera & BLE radio tasks |
| **Display** | 1.3-inch ST7789 Full-Color IPS TFT (`240×240`) | Tear-free double-buffered UI, live camera preview, AI cards & 16 dynamic dials |
| **Camera** | Omnivision OV2640 (`240×240` viewfinder / VGA capture) | Real-time viewfinder, Look & Ask visual reasoning & on-device Face ID |
| **Microphone** | Knowles Digital PDM Microphone | Voice Chat, audio recording & automated Voice Activity Detection (VAD) |
| **Motion Sensor** | 6-Axis IMU (Gyroscope + Accelerometer) | Zero-drift Air Mouse, wrist gestures, step tracking & 3D Digital Twin |
| **Touch Controls** | 4× Capacitive Bezel Pads | Button-free tap, hold, long-hold & combo shortcuts with adaptive calibration |
| **Connectivity** | Bluetooth 5.0 LE & Wi-Fi 4 (`802.11 b/g/n`) | CorLink Web Bluetooth sync & wireless HID mouse/keyboard/media control |
| **Power** | Rechargeable Li-Po Battery | PWM backlight control, configurable sleep timeouts & Battery Saver mode |

---

## 🎛️ Navigation, Bezel Pads & Motion Gestures

Cortex S3 AI replaces mechanical buttons with **4 adaptive capacitive bezel touch pads** (`BACK`, `SELECT`, `LEFT`, `RIGHT`) plus a 6-axis inertial gesture engine:

* **Everyday Navigation:** **LEFT / RIGHT** scroll apps, cards, and sliders; **SELECT** confirms or starts actions; **BACK** returns or cancels. Adaptive baseline tracking keeps touch sensitivity consistent across environments.
* **System-Wide Pad Combos:**
  * **`LEFT + RIGHT`** — **Teleport Home** cleanly from any app straight to the watchface.
  * **`BACK + SELECT`** — **Screen Lock / Unlock** to prevent accidental touches in transit.
  * **`RIGHT + SELECT` (Hold)** — **Power Menu** for Sleep, Reboot, or Power Off.
* **QuickNav Control Center:** Swipe down to access 6 quick tiles — **Brightness** (hold for Battery Saver), **Bluetooth** (hold for pairing passkey), **Flashlight**, **Find My Phone**, **Focus Mode**, and **Settings**.
* **6-Axis Wrist Gestures:** **Raise-to-Wake** smoothly fades up the display as you lift your wrist, **Flick-to-Dismiss** clears alerts or silences ringing alarms, and **Twist-to-Skip** advances the active music track.

---

## ⌚ Built-In Watch Apps (`Cortex OS v3.0`)

Cortex OS ships with **20+ integrated on-watch apps and system modes**, rendered at 60 FPS with zero blocking delays:

### 🎙️ Multimodal AI Studio
* **Voice Chat Assistant:** Push-to-talk + smart Voice Activity Detection (auto-stops after 1.2s of silence) captures clear PDM speech and displays concise, paginated AI answer cards directly on the `240×240` screen.
* **Look & Ask Visual AI:** Streams a live `240×240` OV2640 camera viewfinder; tap to freeze a high-clarity snapshot, speak a question about what you're looking at (translating text, identifying components, solving equations, or inspecting circuits), and read the visual analysis right on your wrist.
* **AI Meeting & Voice Summarizer:** Captures fixed 8 kHz audio with a live 60 FPS waveform and continuous background BLE packet streaming for long recordings, generating full transcripts plus structured 3-bullet executive summaries pushed back to the watch.

### 🌈 Watchface, Personalization & Companion
* **Smart Watchface & 16 Themes:** Bold digital time, date, battery status, Bluetooth indicator, live weather temperature synced from CorLink, and **16 dynamic shader & tactical dials** (including *OLED Dark*, *Synthwave Grid*, *Aurora Borealis*, *Pulse Ring*, *Neon Peaks*, *Starfield*, *Matrix Rain*, *Radar*, *Hexagon Grid*, *Retro Sunset*, *Nebula Purple*, *Stealth Dark*, *Emerald Terminal*, *Cyber Amber*, *Crimson Core*, and *Arctic Ice*).
* **Interactive Pikachu & Pokéball Watchface Companion:** Animated watchface buddy synced with CorLink (`Come Out` / `Push in Pokeball`), automatically resting inside its Pokéball when Battery Saver is enabled.
* **Dual-Style App Carousel:** Switch anytime between an arched **3D Rotary** launcher and a smooth horizontal **Cover Flow** carousel by holding `SELECT`.
* **Buddy Virtual Pet:** Dedicated Tamagotchi-style companion simulation with Feed, Pet, Play, and Nap actions across 8 expressive mood states driven by hunger, energy, and affection timers.

### 🖱️ Spatial Control, Smart Home & Biometrics
* **Zero-Drift BLE Air Mouse:** Turns wrist tilts into wireless PC, Mac, or Smart TV cursor movement with widescreen acceleration, sub-pixel smoothing, and an automatic stillness lock (`< 0.85°/s`) so the cursor never drifts at rest; bezel pads map to Left Click, Right Click, and Scroll.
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
* **My QRs Wallet:** Stores up to 10 scannable QR cards (UPI payment, Wi-Fi login, GitHub, URLs) with automatic screen glare compensation for fast camera scanning.
* **Notifications, Calendar, Flashlight & About:** Grouped phone notifications drawer, leap-year monthly Calendar, 100% white-screen Flashlight mode, Brightness slider, and hardware/memory diagnostics.

---

## 📱 CorLink Companion Web App

**[CorLink](https://sumitrawat2417.github.io/corlink-public/)** is a serverless Progressive Web App built with React 19 + Web Bluetooth (BLE 5.0) for desktop and mobile Chromium browsers. **Everything runs locally on your device (`localStorage`)** — no cloud backend, account login, or tracking servers.

| CorLink Module | What It Adds to the Watch |
| :--- | :--- |
| **Wearable Hub Dashboard** | Live connection pill, battery & RSSI telemetry, `12H/24H` clock toggle, auto time sync, PWM screen brightness (`10%–100%`), sleep timeout (`15s / 30s / 60s / Always-On`), 6 curated dial presets, Battery Saver toggle, and live local Weather & Temperature sync |
| **Pikachu Watchface Companion** | Official sprite stage with contextual capture/release button synced instantaneously with the watchface |
| **Interactive Smart Home Cutaway** | Isometric SVG home visualization with live lighting glow, spinning fan animation, AC status, and two-way pop-up alerts whenever toggled from either watch or app |
| **Spatial Radar HUD & 3D Twin** | Calibrated `2m / 5m / 10m` polar radar & room map with RSSI log-distance estimate and compass heading, alongside an interactive 3D watch digital twin mirroring live wrist motion |
| **Find My Watch & Find My Phone** | Bidirectional sonar locator with estimated RSSI distance, web sonar chimes, and strobing watch screen/audio alert |
| **Multimodal AI Router & History** | Routes Watch Voice Chat, Look & Ask snapshots, and 8 kHz meeting chunks through Groq Whisper (`DC-offset removal` + adaptive gain normalization) and Llama 3.3 / Vision models (plus local history logs & audio file upload) |
| **Vault, QR, Alarms & Health Sync** | Full CRUD managers with a 16-character password generator, vector SVG QR creator, weekday/weekend alarm bitmasks, and bulk sync straight into watch storage |

---

## 🔒 Proprietary & Confidential Notice

**Cortex S3 AI** is a proprietary research, engineering, and wearable product project by **[Sumit Rawat](https://github.com/sumitrawat2417)**.

> **CONFIDENTIALITY NOTICE:**
> This repository serves strictly as an informational overview and public project showcase. **All source code, firmware architecture, hardware schematics, PCB layouts, CAD models, and internal design documentation are strictly confidential and proprietary.** No source code, schematics, or firmware binaries are published or licensed for public distribution or reverse engineering.
>
> **Copyright © 2026 Sumit Rawat. All Rights Reserved.**
