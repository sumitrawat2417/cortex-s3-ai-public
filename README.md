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

**Cortex S3 AI** is a ground-up wearable hardware platform and embedded operating system (**Cortex OS v3.0**) built around a dual-core 240 MHz ESP32-S3 processor with 8 MB Octal PSRAM, an onboard camera, digital PDM microphone, 6-axis IMU, high-speed 240×240 IPS display, and capacitive bezel controls. Designed to work standalone on the wrist or paired seamlessly with the browser-based **CorLink** companion app over Bluetooth Low Energy, it blends fluid 60 FPS embedded graphics with practical edge and multimodal AI tools.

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

| Component | Specification | Purpose |
| :--- | :--- | :--- |
| **Compute Core** | XIAO ESP32-S3 Sense (Dual-Core LX7 @ 240 MHz, 8 MB PSRAM, 8 MB Flash) | Runs 60 FPS UI, audio/camera streaming & BLE/Wi-Fi |
| **Display** | 1.3-inch ST7789 Full-Color IPS TFT (`240×240`) | Crisp watchface, camera viewfinder, AI cards & live shaders |
| **Camera** | Omnivision OV2640 (`240×240` preview / VGA capture) | Live viewfinder, Look & Ask visual AI & Face ID |
| **Microphone** | Knowles Digital PDM Microphone | Voice Chat, audio memos & meeting capture |
| **Motion Sensor** | 6-Axis IMU (Gyroscope + Accelerometer) | Zero-drift Air Mouse & real-time 3D Digital Twin |
| **Controls** | 4× Capacitive Bezel Touch Pads | Smooth navigation & gesture shortcuts with auto-calibration |
| **Connectivity** | Bluetooth 5.0 LE & Wi-Fi 4 (`802.11 b/g/n`) | CorLink pairing, BLE HID PC mouse/keyboard & cloud AI relay |
| **Power** | Rechargeable Li-Po Battery | Backlight PWM control, auto-sleep & Battery Saver mode |

---

## 🌟 Core Capabilities

### 🎙️ Multimodal AI Studio (Voice, Vision & Meetings)
* **Voice Chat Assistant:** Ask questions directly from your wrist with Voice Activity Detection auto-stop, rapid Whisper transcription, and wrapped AI answer cards sized for the watch display.
* **Look & Ask Visual AI:** Open the live `240×240` camera viewfinder, tap to freeze a frame, ask a spoken question about what the watch sees (text translation, circuit inspection, math solving, object identification), and read the visual analysis right on screen.
* **Audio Recorder & AI Summarizer:** Capture extended voice memos or meetings in PSRAM/BLE streaming mode with live waveform visuals and generate structured 3-bullet summaries + action takeaways via CorLink.

### ⌚ 60 FPS Cortex OS & Personalized Watchface
* **Tear-Free 60 FPS UI:** Smooth double-buffered graphics engine with rotary app launcher, quick-settings drawer, screen brightness control, Flashlight, and adaptive capacitive touch calibration.
* **16 Dynamic & Minimal Dial Themes:** Built-in procedural live shaders and sleek tactical dials (from OLED Dark, Synthwave, Aurora, and Matrix Rain to Nebula Purple, Emerald Terminal, and Arctic Ice).
* **Live Weather & Watchface Companion:** Displays live local temperature & weather synced from CorLink alongside an interactive **Pikachu & Pokéball** watchface companion that toggles cleanly and enters rest mode when Battery Saver is active.
* **Virtual Pet & Wellness:** Dedicated Tamagotchi-style virtual pet simulator, Focus Pomodoro timer, guided breathing circle, and scheduled Hydration, Meal & Medication reminders.

### 🔗 Connected Ecosystem (CorLink BLE Sync)
* **Bidirectional Smart Home Control:** Toggle connected room appliances (Living Light, Ceiling Fan, Bedroom Light, Smart AC) directly from the watch or synced CorLink dashboard.
* **Find My Watch & Find My Phone:** Trigger audible/visual watch alerts with approximate RSSI distance from CorLink, or ring your connected smartphone straight from your wrist.
* **3D Digital Twin Telemetry:** Stream live 6-axis wrist orientation directly to an interactive 3D watch twin inside CorLink.

### 🖱️ Wireless PC Control, Security & Utilities
* **Zero-Drift BLE Air Mouse:** Control your PC, Mac, or Smart TV cursor by tilting your wrist, featuring intelligent stillness drift-lock and capacitive Left Click, Right Click, and Scroll pads.
* **Biometric Face ID:** Quick camera-assisted face unlock right on the watch.
* **PIN-Protected Password Vault & Auto-Type:** Store credentials synced with CorLink under a 4-digit PIN and stream them directly into paired computer login prompts over BLE HID.
* **Macro Deck & Media Remote:** Wireless media playback controls, presentation slide navigation, and quick desktop hotkeys.
* **Everyday Toolset:** Recursive AST expression Calculator, On-Wrist QR Code wallet (UPI, Wi-Fi, URLs), Alarms/Stopwatch/Timer Clock Suite, Calendar, and System Info diagnostics.

---

## 🔒 Proprietary & Confidential Notice

**Cortex S3 AI** is a proprietary research, engineering, and wearable product project by **[Sumit Rawat](https://github.com/sumitrawat2417)**.

> **CONFIDENTIALITY NOTICE:**
> This repository serves strictly as a high-level informational overview and project showcase. **All source code, firmware architecture, hardware schematics, PCB layouts, CAD models, and detailed design specifications are strictly confidential and proprietary.** No source code, schematics, or firmware binaries are published or licensed for public distribution or reverse engineering.
>
> **Copyright © 2026 Sumit Rawat. All Rights Reserved.**
