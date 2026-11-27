# RealVox™ Offline Voice Biometrics SDK (v2.0)

**High-precision, low-latency native C/C++17 engine for Windows x64 built for deterministic speaker verification, multi-sample voiceprint enrollment, and active liveness detection (Anti-Spoofing) — 100% offline with zero cloud dependencies and zero recurring royalties.**

[![Platform](https://shields.io)](https://github.com)
[![Engine](https://shields.io)](https://gumroad.com)
[![Deployment](https://shields.io)](https://gumroad.com)

<img width="326" height="449" alt="screen_2026-11-27 172752" src="https://github.com/user-attachments/assets/c217b8a3-603e-4347-b5eb-3a4bb92165fd" />

---

## Overview

**RealVox™** empowers developers, fintechs, call centers, and enterprise security teams to embed real-time voice authentication and synthetic voice defense directly into Windows applications without sending sensitive biometric audio to third-party cloud APIs.

* **100% Air-Gapped & On-Premise:** All acoustic conditioning, biometric extraction, and liveness inference run locally on Windows x64.
* **Seamless Scale from Edge to Enterprise:** Deploy the exact same black-box native engine from lightweight single-device apps up to massive multi-million user infrastructures — stateless Base64 voiceprint tokens require zero architecture rewrites as you scale.
* **Pure C ABI (`realvox_api.h`):** Integrate effortlessly into C, C++, C#, Python (`ctypes`), Rust, Go, or Delphi applications.
* **Multi-Sample Master Enrollment (`realvox_enroll`):** Evaluates 2 to 10 voice samples with configurable consistency thresholds to generate a hardened Master Voiceprint token (`1048` chars Base64).
* **1:1 Speaker Verification (`realvox_compare_voiceprints`):** High-precision similarity scoring (`0.00` to `100.00`) with a strict deterministic acceptance threshold.
* **On-Demand Active Liveness / Anti-Spoofing:** Detects synthetic voices, AI voice clones, and replay attacks per capture (`realvox_antispoof_mode`), returning structured JSON telemetry (`HUMAN_PASSED` / `SPOOFING_DETECTED`).
* **Smart Modular Footprint:** Optional Anti-Spoofing module. Omit it in ultra-lightweight deployments to reduce RAM footprint while keeping core speaker verification active without errors.

---

## Free Windows x64 Evaluation Sandbox

Test the real-world recognition accuracy, response speed, and Biometric Trust Index scores locally on your machine using our interactive visual Sandbox:

1. Download **`RealVox-Windows-Sandbox.zip`** from [**GitHub Releases**](https://github.com/unotech-cl/realvox-voice-biometrics-sdk/releases).
2. Extract the archive into a local folder and run **`RealVox_Enterprise_Sandbox.exe`**.
3. Follow the included `QUICKSTART_REALVOX.txt` guide to enroll your voice and test live speaker verification.

🎥 **Live Offline Demo (Unedited):** [Watch on YouTube](https://www.youtube.com/watch?v=0UdlbpkcyrU)

### Sandbox Package Integrity (SHA-256)
* **File:** `RealVox-Windows-Sandbox.zip`
* **SHA-256:** `BAB29EF1E42680D1D4FC7331800254B6016E1146416B4BD0DD1E4CC98A976A93`

---

## Commercial SDK Edition (Production Integration)

Ready to integrate RealVox™ into your production software? The **Commercial License (v2.0)** includes the embeddable native binaries, C ABI headers, full JSON telemetry, and the dedicated Neural Anti-Spoofing defense module:

* `realvox_core.dll` & `realvox_core.lib` (Production Windows x64 native engine)
* `include/realvox_api.h` (Clean C ABI header file)
* Encrypted Runtime Models (`.bin`) + `onnxruntime.dll`
* `license_key.txt` (Perpetual commercial license key valid through `2099-12-31` — zero recurring royalties)
* `realvox_sdk_demo.py` + `test.wav` & `test_spoofing.wav` (Ready-to-run integration suite & test samples)
* `docs/API_REFERENCE.md`, `docs/LICENSE.txt`, & `docs/THIRD_PARTY_NOTICES.txt`

👉 **[Get the Perpetual Commercial SDK on Gumroad](https://moralescape75.gumroad.com/l/realvox-sdk)**

---

## Technical Specifications

| Attribute | Specification |
| :--- | :--- |
| **Target Platform** | Windows 10 / 11 / Server (x64) |
| **Audio Format** | `16,000 Hz`, `16-bit Signed PCM` (Mono), raw PCM or standard WAV header |
| **Audio Duration** | `2.0s` to `30.0s` |
| **Voiceprint Token** | Stateless `1048`-character Base64 string |
| **API Output** | Deterministic UTF-8 JSON telemetry & standard integer status codes (`0` – `9999`) |

---

## Enterprise & Custom Licensing

Need custom deployment builds, OEM redistribution licensing, or dedicated integration support? Contact our engineering team at **`contacto@unotech.cl`**.

*Developed by **Unotech** (`contacto@unotech.cl`)*

