<div align="center">

# 🫀 Edge-Based Heart Rate Variability & Stress Monitoring

### *Real-Time Autonomous Physiological Analytics & Autonomic Stress Classification on Embedded Microcontrollers*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language: C++17](https://img.shields.io/badge/Language-C%2B%2B17-00599C.svg?style=flat&logo=c%2B%2B)](hrv_stress_monitor.ino)
[![Framework: Arduino / PlatformIO](https://img.shields.io/badge/Framework-Arduino%20%7C%20PlatformIO-00979D.svg?style=flat&logo=arduino)](DEVELOPMENT.md)
[![Sensor: MAX30102 PPG](https://img.shields.io/badge/Sensor-MAX30102%20PPG-FF6F00.svg?style=flat)](ARCHITECTURE.md)
[![Display: SSD1306 OLED](https://img.shields.io/badge/Display-SSD1306%20128x64-339933.svg?style=flat)](ARCHITECTURE.md)
[![Sampling: 100Hz IIR](https://img.shields.io/badge/Sampling-100Hz%20IIR-red.svg)](ARCHITECTURE.md)
[![Memory: Zero Malloc](https://img.shields.io/badge/Memory-Zero%20Dynamic%20Allocation-brightgreen.svg)](ARCHITECTURE.md)

</div>

---

## 📌 Table of Contents
- [Executive Overview](#-executive-overview)
- [Key Features](#-key-features)
- [Hardware Schematic & Pinout](#-hardware-schematic--pinout)
- [Algorithmic Signal Processing Pipeline](#-algorithmic-signal-processing-pipeline)
- [Mathematical Foundation](#-mathematical-foundation)
- [OLED Display Interface Layout](#-oled-display-interface-layout)
- [Quick Start Guide](#-quick-start-guide)
- [Serial Telemetry Output](#-serial-telemetry-output)
- [Repository Architecture](#-repository-architecture)
- [Documentation Index](#-documentation-index)
- [License](#-license)

---

## 🩺 Executive Overview

**Edge-Based Heart Rate Variability Monitoring** is an embedded biomedical sensing and digital signal processing (DSP) system designed for real-time physiological stress tracking directly on resource-constrained edge microcontrollers (ESP32, STM32, Arduino).

By capturing raw Photoplethysmogram (PPG) infrared optical signals using the **MAX30102** sensor at **100 Hz**, applying a 1st-order IIR low-pass filter, detecting inter-beat intervals ($RR$ intervals), and computing the Root Mean Square of Successive Differences (**RMSSD**), the system classifies autonomic nervous system activity into discrete stress levels (**Relaxed**, **Moderate**, **High Stress**) in real time.

```
 +------------------+     I2C @ 400kHz     +-------------------+     OLED Display (128x64)
 | MAX30102 Sensor  |  ----------------->  |   Microcontroller |  ------------------------> [ HR: 74 BPM ]
 |  (Raw IR PPG)    |                      | (ESP32/Arduino)   |                            [ RMSSD: 42.5 ms ]
 +------------------+                      +-------------------+                            [ Status: RELAXED ]
                                                     |
                                                     v (115200 Baud Serial Telemetry)
```

---

## ✨ Key Features

- ⚡ **Low-Latency Edge Processing**: Executes 100 Hz optical sampling, IIR filtering, and peak detection without external cloud dependencies.
- 🧹 **1st-Order IIR Low-Pass Signal Filter**: Cutoff frequency $\approx 5\,\text{Hz}$ ($\alpha = 0.24$) removes high-frequency muscle artifacts and ambient light flicker.
- 🎯 **Adaptive Physiological Peak Gate**: Validates beat intervals against human physiological limits ($300\,\text{ms} \le RR \le 2000\,\text{ms}$, equivalent to $30 \text{--} 200\,\text{BPM}$).
- 📈 **Real-Time RMSSD Computation**: Maintains a sliding 30-beat circular buffer ($RR$ interval history) for rolling HRV calculation.
- 📊 **Autonomic Stress Classifier**: Categorizes user stress into **Relaxed** ($\text{RMSSD} > 40\,\text{ms}$), **Moderate** ($25 < \text{RMSSD} \le 40\,\text{ms}$), and **High Stress** ($\text{RMSSD} \le 25\,\text{ms}$).
- 📺 **OLED Real-Time UI Dashboard**: 2 Hz refresh rate on SSD1306 monochrome screen with high-contrast inverted status badges and buffer sample indicator.
- 🔒 **Zero Dynamic Memory Allocation**: Static memory footprint guarantees long-term embedded stability with zero risk of heap fragmentation.

---

## 🔌 Hardware Schematic & Pinout

The system connects all peripheral IC modules via a shared I2C bus operating at $400\,\text{kHz}$ fast mode.

![Electrical Circuit Schematic Diagram](docs/assets/schematic_diagram.png)

### ⚡ Circuit Wiring Schematic

```
                      +-------------------+
                      |   ESP32 / MCU     |
                      |                   |
                      |        3V3 -------+--------+-----------+
                      |        GND -------+----+---|-------+   |
                      |                   |    |   |       |   |
                      |     GPIO21 (SDA) -+----+---|--[R1]-+   | (4.7k Pull-up)
                      |     GPIO22 (SCL) -+----+---|--[R2]-+   | (4.7k Pull-up)
                      +-------------------+    |   |       |   |
                                               |   |       |   |
                         +---------------------+   |       |   |
                         |                         |       |   |
                         |  +----------------------+       |   |
                         |  |                              |   |
            +------------v--v---------+         +----------v---v----------+
            | MAX30102 Optical Sensor |         | SSD1306 OLED (128x64)   |
            |                         |         |                         |
            |  [1] VCC  <-------------|---------|-------- [1] VCC         |
            |  [2] GND  <-------------|---------|-------- [2] GND         |
            |  [3] SDA  <-------------+---------|-------- [3] SDA         |
            |  [4] SCL  <-----------------------+-------- [4] SCL         |
            +-------------------------+         +-------------------------+
```

### 📌 Pin Mapping Matrix

| Component Pin | MAX30102 Sensor | SSD1306 OLED (128x64) | ESP32 Pin | Arduino Uno / Nano | STM32 Blue Pill |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VCC** | 3.3V | 3.3V / 5V | `3.3V` | `3.3V` / `5V` | `3.3V` |
| **GND** | GND | GND | `GND` | `GND` | `GND` |
| **SDA** | SDA | SDA | `GPIO 21` | `A4` | `PB7` |
| **SCL** | SCL | SCL | `GPIO 22` | `A5` | `PB6` |
| **INT** | INT (Optional) | N/A | Unused / `GPIO 19` | Unused / `D2` | Unused |

> [!WARNING]
> The MAX30102 sensor operates at **3.3V logic level**. Connecting the MAX30102 `VCC` pin directly to 5V power rails will permanently damage the optical sensor IC.

---

## 🔄 Algorithmic Signal Processing Pipeline

The system processes optical PPG raw infrared values through a deterministic sequence:

```mermaid
flowchart TD
    A[Raw IR Optical PPG Sample @ 100 Hz] --> B{Finger Detection<br/>IR Raw > 50,000?}
    B -- No --> C[Reset Buffers & Display Finger Prompt]
    B -- Yes --> D[1st-Order IIR Low-Pass Filter<br/>alpha = 0.24, fc ≈ 5 Hz]
    D --> E[SparkFun Peak Detection Gate]
    E --> F{Valid Beat Interval?<br/>300ms <= RR <= 2000ms}
    F -- No --> G[Discard Sample & Wait]
    F -- Yes --> H[Update Rolling 4-Beat BPM Average]
    H --> I[Push RR Interval to 30-Sample Circular Buffer]
    I --> J[Compute RMSSD Equation over Window]
    J --> K[Classify Stress Boundary T1=40ms, T2=25ms]
    K --> L[Render OLED UI & Stream Serial Telemetry]
```

---

## 🧮 Mathematical Foundation

### 1. Low-Pass Filter Equation (IIR)
To isolate the cardiac PPG waveform from high-frequency electromagnetic and motion noise:
$$y[n] = \alpha \cdot x[n] + (1 - \alpha) \cdot y[n-1]$$
where $\alpha = 0.24$ at $f_s = 100\,\text{Hz}$, providing a $-3\,\text{dB}$ cutoff frequency $f_c \approx 5\,\text{Hz}$.

### 2. Root Mean Square of Successive Differences (RMSSD)
RMSSD quantifies short-term parasympathetic vagal activity:
$$\text{RMSSD} = \sqrt{\frac{1}{N-1} \sum_{i=1}^{N-1} \left( RR_{i+1} - RR_{i} \right)^2}$$
where $N = \min(\text{rrCount}, 30)$ represents the sample size within the circular window.

### 3. Autonomic Stress Decision Boundaries
```
        High Stress            Moderate Stress              Relaxed
   [====================|========================|=========================> RMSSD (ms)
   0                   25                       40
```

---

## 🖥️ OLED Display Interface Layout

The display uses an Adafruit SSD1306 driver to present telemetry at $2\,\text{Hz}$.

```
+-----------------------------------+
| HRV Stress Monitor                |  <- Top Header (Text Size 1)
|-----------------------------------|  <- Horizontal Divider Line
| HR: 74 BPM                        |  <- Live Heart Rate (Size 2 Number)
| RMSSD: 42.5 ms                    |  <- HRV Value (Size 1)
| Stress: [ RELAXED ]               |  <- Inverted Highlighted Badge
| Samples: 30/30                    |  <- Circular Buffer Window Fill
+-----------------------------------+
```

---

## 🚀 Quick Start Guide

### Prerequisites
1. **Arduino IDE 2.x** or **PlatformIO IDE / CLI**.
2. Installed Libraries (via Arduino Library Manager):
   - `SparkFun MAX3010x Pulse and Proximity Sensor Library` (`MAX30105.h`)
   - `Adafruit SSD1306` (`Adafruit_SSD1306.h`)
   - `Adafruit GFX Library` (`Adafruit_GFX.h`)

### Flashing via Arduino IDE
1. Connect microcontroller via USB.
2. Clone the repository:
   ```bash
   git clone https://github.com/gaminization/Edge-Based-Heart-Rate-Variability-Monitoring.git
   cd Edge-Based-Heart-Rate-Variability-Monitoring
   ```
3. Open [`hrv_stress_monitor.ino`](file:///home/gaminizer/Projects/Edge-Based-Heart-Rate-Variability-Monitoring/hrv_stress_monitor.ino).
4. Select your Target Board (e.g., **ESP32 Dev Module** or **Arduino Uno**) and COM Port.
5. Click **Upload** ($\rightarrow$). Open **Serial Monitor** at **115200 Baud**.

---

## 📊 Serial Telemetry Output

When running, the microcontroller outputs CSV-formatted telemetry log lines:

```csv
HRV Stress Monitor — Starting...
MAX30102 initialized at 100 Hz.
System ready. Place finger on sensor.
RR_ms=812  BPM=73
RR_ms=805  BPM=74  RMSSD=7.0ms   State=High Stress
RR_ms=830  BPM=73  RMSSD=18.5ms  State=High Stress
RR_ms=790  BPM=74  RMSSD=29.2ms  State=Moderate
RR_ms=845  BPM=72  RMSSD=41.8ms  State=Relaxed
```

---

## 📂 Repository Architecture

```
Edge-Based-Heart-Rate-Variability-Monitoring/
├── hrv_stress_monitor.ino       # Core Arduino/C++ firmware application
├── README.md                     # Main repository documentation & guide
├── ARCHITECTURE.md               # Hardware/Software DSP architectural specification
├── DEVELOPMENT.md                # Development, build, flashing & debugging guide
├── CONTRIBUTING.md               # Contribution workflow & hardware testing rules
├── CHANGELOG.md                  # Release history & version change log
├── TIMELINE.md                   # Project development roadmap & future phases
├── LICENSE                       # MIT License
└── docs/
    └── assets/
        └── schematic_diagram.png # Clean electronic circuit schematic diagram
```

---

## 📖 Documentation Index

For detailed technical references, inspect the complete documentation suite:

| Document | Description |
| :--- | :--- |
| 🏗️ [ARCHITECTURE.md](file:///home/gaminizer/Projects/Edge-Based-Heart-Rate-Variability-Monitoring/ARCHITECTURE.md) | In-depth DSP mathematical derivations, state machine diagrams, and RAM layout. |
| 🛠️ [DEVELOPMENT.md](file:///home/gaminizer/Projects/Edge-Based-Heart-Rate-Variability-Monitoring/DEVELOPMENT.md) | Environment setup, PlatformIO configuration, troubleshooting, and testing harness. |
| 🤝 [CONTRIBUTING.md](file:///home/gaminizer/Projects/Edge-Based-Heart-Rate-Variability-Monitoring/CONTRIBUTING.md) | Branching guidelines, conventional commit rules, and hardware verification test protocols. |
| 📜 [CHANGELOG.md](file:///home/gaminizer/Projects/Edge-Based-Heart-Rate-Variability-Monitoring/CHANGELOG.md) | Release history, bug fixes, and feature evolution log. |
| 🗺️ [TIMELINE.md](file:///home/gaminizer/Projects/Edge-Based-Heart-Rate-Variability-Monitoring/TIMELINE.md) | Milestone history, feature timeline, and upcoming BLE/Edge AI roadmap. |

---

## 📄 License

This repository is licensed under the **MIT License**. See [LICENSE](file:///home/gaminizer/Projects/Edge-Based-Heart-Rate-Variability-Monitoring/LICENSE) for details.
