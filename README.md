# Trinh Hoang Dung (`hdung274520`)

**Electronics & Telecommunications @ HCMUT (VNU-HCM)** · Biomedical Electronics · Embedded Systems · Edge AI

[![HCMUT](https://img.shields.io/badge/HCMUT-K2023%20EEE-1F2937?style=flat-square)](https://github.com/hdung274520)
[![Location](https://img.shields.io/badge/Ho_Chi_Minh_City-Vietnam-374151?style=flat-square)](https://github.com/hdung274520)
[![TOEIC](https://img.shields.io/badge/TOEIC-830-0F766E?style=flat-square)](https://github.com/hdung274520)
[![Email](https://img.shields.io/badge/Email-hdung274520%40gmail.com-2563EB?style=flat-square&logo=gmail&logoColor=white)](mailto:hdung274520@gmail.com)

Undergraduate in Electronics & Telecommunications at Ho Chi Minh City University of Technology, specializing in **Biomedical Electronics**. I build end-to-end engineering systems spanning PCB/RF hardware, STM32/ESP32/Raspberry Pi firmware, medical AI/DSP pipelines, and cross-platform software in Rust, Python, Kotlin, and TypeScript.

---

## Featured Projects

### [HCMUT-Project](https://github.com/hdung274520/HCMUT-Project) — Medical Signal Audio Assistant ([Live Dashboard](https://hdung274520.github.io/HCMUT-Project/))
Edge IoT gateway and real-time voice assistant for EEG, sleep, and vital-sign monitoring on Raspberry Pi 4.
- Acquires BLE streams from **Muse 2** (4-ch EEG / PPG via BrainFlow), **Magene H303** (ECG HR / HRV), and **Yuwell YX110** (SpO₂).
- Implements a FastAPI offline/cloud voice pipeline (**Vosk / Whisper** STT, **Gemini** LLM, **Piper** TTS), SciPy vitals analysis, AWS cloud sync, web dashboard, and GitHub Actions JSON-schema CI.

### [EM625x100v112](https://github.com/hdung274520/EM625x100v112) — Nplay AIM10 USB HID Driver & Utility (Rust)
Native cross-platform GUI/CLI replacing vendor Windows software for the Nplay AIM10 mouse (PixArt PAW3325, USB HID `248a:5b2f` / `5b2e`).
- Reverse-engineered the USB HID protocol (`PROTOCOL.md`) to support 6-level DPI, 125–1000 Hz polling, LED modes, 125-event macros, battery telemetry, and 5 JSON profiles.
- Includes a system-tray daemon (Linux Wayland & Windows), packet-level verification tests, Fedora RPM / udev packaging, and automated Windows Inno Setup builds via GitHub Actions.

### [HCMUT-Proj1-AI_DICOM](https://github.com/hdung274520/HCMUT-Proj1-AI_DICOM) — AI-Assisted DICOM Lung CT Pipeline & 3D Reconstruction
Modular Python batch pipeline processing **LIDC-IDRI** chest CT scans with `Pydicom`, `Pylidc`, `MONAI`, and `Scikit-Image`.
- Automates Hounsfield Unit (HU) windowing, lung region masking, clinician nodule ground-truth mapping, and multithreaded **Marching Cubes** 3D `.obj` mesh export.

### [QR-app](https://github.com/hdung274520/QR-app) — QuickQR Android ([Releases](https://github.com/hdung274520/QR-app/releases))
Native Kotlin app (One UI & Material 3 Expressive) displaying **VietQR (NAPAS 247, 60+ banks)** and **MoMo** payment codes in a floating blur popup (`FLAG_BLUR_BEHIND`).
- Supports local multi-account management, Samsung Modes & Routines / Quick Settings Tile triggers, and CI APK builds.

---

## Team & Organization Contributions

| Repository | Role & Contributions | Stack |
| :--- | :--- | :--- |
| [**dungcathanglthtn261**](https://github.com/dungcathanglthtn261/dungcathanglthtn261)<br>*Smart Irrigation System* | Co-developed 5-task FreeRTOS firmware on STM32F103C8 (AUTO/MANUAL hysteresis, fault recovery, ADC calibration, I²C LCD 1602, USB CDC/UART telemetry), 2-layer 10×10 cm KiCad PCB (0 ERC/DRC errors), Renode emulation, and Mokxi/Wokwi simulation. | `C` `STM32` `FreeRTOS` `KiCad` `Renode` |
| [**deeyu-hcmut.github.io**](https://github.com/deeyu-hcmut/deeyu-hcmut.github.io) · [Live](https://deeyu-hcmut.github.io/)<br>*FEE Portal (HCMUT EEE Youth Union)* | Official faculty portal for events, QR ticketing/check-in, and member management. Contributed Firebase Auth/Firestore integration, bundle & GitHub Pages performance optimization, privacy-compliance flows, and automated `firestore.rules` CI tests. | `React 19` `TypeScript` `Vite` `Firebase` `Apps Script` |
| [**chiensondung / ML Project**](https://github.com/chiensondung/HCMUT-AnIntroductiontoMachineLearningandApplication-Project)<br>*Diabetes Readmission Prediction (UCI 101k)* | Multi-branch reproducible ML pipeline over 101,766 clinical encounters. Owned ID/leakage cleanup, train-only One-Hot encoding, from-scratch NumPy k-NN & Softmax Regression (tuned by validation macro-F1), confusion-matrix evaluation, and team Colab runner. | `Python` `NumPy` `Scikit-Learn` `Jupyter` |

---

## Hardware, RF & Biomedical Engineering

| Repository | Description | Stack |
| :--- | :--- | :--- |
| [**HCMUT-CommunicationElectronicsCircuits-Project**](https://github.com/hdung274520/HCMUT-CommunicationElectronicsCircuits-Project) | Altium Designer schematics, multi-layer PCB layout, RF impedance matching, LC power filtering, CAN & XDS110 debugger, and OutJob files for TI **xWR1843BOOST** (77–81 GHz mmWave radar). | `Altium Designer` `RF PCB` |
| [**HCMUT-MicrowaveEngineer**](https://github.com/hdung274520/HCMUT-MicrowaveEngineer) · [Smith Chart Solver](https://hdung274520.github.io/HCMUT-MicrowaveEngineer/) | 5G n78 (3.5 GHz) impedance-matching comparison (L-section LC, Single-Stub, λ/4 transformer) automated with Cadence AWR (`pyawr`) & Ansys HFSS 3D EM (`PyAEDT`), plus an interactive web Smith Chart Solver. | `HFSS` `AWR` `Python` `LaTeX` |
| [**HCMUT-BiomedicalElectronics-Project**](https://github.com/hdung274520/HCMUT-BiomedicalElectronics-Project) | ESP32/C++ PlatformIO posture-monitoring wearable using MPU6050 IMU, NVS calibration, finite-state machine, buzzer/LED feedback, and Wi-Fi Discord alerts. | `C++` `ESP32` `PlatformIO` `MPU6050` |

---

## Interactive Engineering Labs & Utilities

| Repository | Description | Stack |
| :--- | :--- | :--- |
| [**HCMUT-EmbeddedSystemProgramming**](https://github.com/hdung274520/HCMUT-EmbeddedSystemProgramming) · [Live](https://hdung274520.github.io/HCMUT-EmbeddedSystemProgramming/) | Static web lab for STM32 / ARM Cortex-M Embedded C: 17 chapters, 23 GCC/UBSan auto-graded exercises via Compiler Explorer with mock `stm32f4xx.h`, and Bit-band / USART_BRR / SysTick / Ring Buffer tools. | `JavaScript` `C` `GCC / UBSan` |
| [**HCMUT-AnIntroductiontoMachineLearningandApplication**](https://github.com/hdung274520/HCMUT-AnIntroductiontoMachineLearningandApplication) · [Live](https://hdung274520.github.io/HCMUT-AnIntroductiontoMachineLearningandApplication/) | Interactive ML lab (HCMUT EE3169): 6 KaTeX theory modules, 6 HTML5 Canvas algorithm visualizers, quizzes, and an in-browser **Pyodide WASM** Python sandbox (NumPy, Pandas, Scikit-Learn, Matplotlib). | `JavaScript` `Canvas` `Pyodide WASM` `KaTeX` |
| [**HCMUT-DataCommunicationsandNetworking-Project**](https://github.com/hdung274520/HCMUT-DataCommunicationsandNetworking-Project) | Desktop simulator for Parity, 2D BCC (single-bit error correction), and CRC Modulo-2 channel coding with interactive bit-flipping noise injection. | `Python` `PyQt5` |
| [**Diennuoc1003**](https://github.com/hdung274520/Diennuoc1003) · [Live](https://hdung274520.github.io/Diennuoc1003/) | Single-file Firebase-synced utility billing web app with automatic bill text parsing, day-weighted cost splitting, and per-person VietQR generation. | `HTML/JS` `Firebase` `VietQR` |

---

## Tech Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Languages** | Python · C/C++ · Rust · Kotlin · TypeScript / JavaScript · LaTeX |
| **Embedded & IoT** | STM32 (FreeRTOS, CubeIDE, Renode) · ESP32 (PlatformIO) · Raspberry Pi 4 · USB HID/CDC · BLE · I²C / SPI / UART |
| **Hardware & RF CAD** | KiCad · Altium Designer · Ansys HFSS (`PyAEDT`) · Cadence AWR (`pyawr`) · Keysight ADS · Quartus · Cadence Xcelium |
| **AI / ML & Biomedical DSP** | NumPy · SciPy · Scikit-Learn · PyTorch · MONAI · Pydicom / Pylidc · FastAPI · Vosk / Whisper · Piper |
| **Web, Mobile & DevOps** | React 19 · Vite · Tailwind CSS · Android (Kotlin) · PyQt5 · Firebase · AWS · GitHub Actions CI · Docker · Linux |

---

## Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=hdung274520&theme=github-dark&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=hdung274520&theme=default&hide_border=true" />
    <img src="https://streak-stats.demolab.com?user=hdung274520&theme=github-dark&hide_border=true" alt="GitHub Streak" />
  </picture>
</p>
