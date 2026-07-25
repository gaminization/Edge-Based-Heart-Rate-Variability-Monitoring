# Project Timeline & Development Roadmap — Edge-Based HRV Monitoring

This document details the milestone history, current project status, and future technical roadmap for the **Edge-Based Heart Rate Variability & Stress Monitoring** platform.

---

## 🗺️ Milestone Roadmap Overview

```mermaid
gantt
    title Edge-Based HRV Monitor Development Roadmap
    dateFormat  YYYY-MM-DD
    section Phase 1: PoC & Driver
    MAX30102 I2C Driver & Raw Sampling :done, p1, 2026-03-01, 2026-03-20
    Finger Presence Safety Gate        :done, p2, 2026-03-21, 2026-03-31
    section Phase 2: DSP & Filtering
    1st-Order IIR Low-Pass Filter       :done, p3, 2026-04-01, 2026-04-10
    Physiological Range Gate (30-200BPM):done, p4, 2026-04-05, 2026-04-13
    section Phase 3: HRV Engine
    30-Sample Circular Buffer Engine   :done, p5, 2026-04-10, 2026-04-20
    RMSSD Formula Implementation       :done, p6, 2026-04-15, 2026-04-25
    Autonomic Stress Matrix            :done, p7, 2026-04-20, 2026-04-30
    section Phase 4: UI & Docs
    SSD1306 OLED Screen Renderer       :done, p8, 2026-05-01, 2026-05-15
    Comprehensive Documentation Overhaul:done, p9, 2026-07-01, 2026-07-25
    section Phase 5: Wireless & AI
    BLE Heart Rate & HRV Profile (ESP32):active, p10, 2026-08-01, 2026-10-31
    Frequency-Domain FFT (LF/HF Ratio)  :future, p11, 2026-11-01, 2026-12-31
    TinyML On-Device Stress Classifier  :future, p12, 2027-01-01, 2027-03-31
```

---

## 📌 Phase Breakdown

### Phase 1: Proof of Concept & Sensor Driver (`v0.1.0-alpha`)
- **Status**: ✅ Completed (March 2026)
- **Key Deliverables**:
  - Integrated SparkFun MAX30102 I2C driver operating at $100\,\text{Hz}$ sampling frequency.
  - Implemented raw infrared signal threshold gate ($> 50,000$) for finger presence detection.
  - Configured $115200\,\text{Baud}$ telemetry output for raw IR debug lines.

### Phase 2: Embedded DSP & Noise Filtering (`v0.1.0-beta`)
- **Status**: ✅ Completed (April 2026)
- **Key Deliverables**:
  - Designed single-pole IIR low-pass filter ($\alpha = 0.24, f_c \approx 5\,\text{Hz}$) to eliminate high-frequency motion artifacts.
  - Added SparkFun peak detector with physiological inter-beat range gate ($300 \le RR \le 2000\,\text{ms}$).
  - Built rolling 4-beat average for stable heart rate display.

### Phase 3: HRV Engine & Stress Classifier (`v0.1.0`)
- **Status**: ✅ Completed (April 2026)
- **Key Deliverables**:
  - Engineered 30-sample static circular buffer for zero-allocation $RR$ interval history.
  - Coded mathematical RMSSD derivation for rolling time-domain HRV computation.
  - Established three-tier stress boundary matrix (`Relaxed`, `Moderate`, `High Stress`).

### Phase 4: OLED UI Integration & Documentation Suite (`v1.0.0`)
- **Status**: ✅ Completed (July 2026)
- **Key Deliverables**:
  - Implemented SSD1306 OLED $128 \times 64$ graphics dashboard updating at $2\,\text{Hz}$.
  - Created inverted background badge system for visual stress feedback.
  - Conducted complete audit and overhaul of all documentation files (`README`, `ARCHITECTURE`, `DEVELOPMENT`, `CONTRIBUTING`, `CHANGELOG`, `TIMELINE`).
  - Generated photorealistic hero banner graphics, hardware setup renders, and OLED UI previews.

### Phase 5: Wireless Telemetry & Edge AI Expansion (Upcoming Roadmap)
- **Status**: 🔄 Planned / In Progress (Q4 2026 -- Q1 2027)
- **Key Deliverables**:
  - **Bluetooth Low Energy (BLE)**: Broadcast standard BLE Heart Rate Service (UUID `0x180D`) and custom HRV RMSSD characteristic on ESP32 target boards.
  - **Frequency-Domain HRV**: Implement lightweight Radix-2 FFT to extract Low Frequency ($0.04 \text{--} 0.15\,\text{Hz}$) and High Frequency ($0.15 \text{--} 0.4\,\text{Hz}$) spectral power for LF/HF autonomic balance calculation.
  - **TinyML Classifier**: Train a lightweight TensorFlow Lite for Microcontrollers (TFLite Micro) classifier for personalized stress anomaly detection.
EOF
