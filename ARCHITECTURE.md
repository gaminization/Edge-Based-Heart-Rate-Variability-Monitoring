# System Architecture Specification — Edge-Based HRV & Stress Monitor

This document details the architectural design, hardware interface specifications, digital signal processing (DSP) algorithms, mathematical formulas, state machine logic, and memory allocation model of the **Edge-Based Heart Rate Variability Monitoring** firmware.

---

## 🏛️ System Overview

The firmware operates as a deterministic, edge-computed physiological analytics engine. It transforms raw optical photoplethysmography (PPG) data into actionable HRV metrics and autonomic nervous system (ANS) stress categories without external cloud or mobile host dependencies.

```
 +-----------------------------------------------------------------------------------+
 |                                HARDWARE LAYER                                     |
 |  +--------------------+        I2C Bus (400 kHz)         +---------------------+  |
 |  | MAX30102 PPG Sensor| <------------------------------> | SSD1306 OLED Screen |  |
 |  +--------------------+                                  +---------------------+  |
 +----------------------------------------|------------------------------------------+
                                          |
 +----------------------------------------v------------------------------------------+
 |                              FIRMWARE DSP LAYER                                   |
 |  +--------------------+    +--------------------+    +-------------------------+  |
 |  |  Raw IR Sampler    | -> |  1st-Order IIR LPF | -> | SparkFun Beat Detector  |  |
 |  |  (100 Hz Loop)     |    |  (alpha = 0.24)    |    | & Range Gate (30-200BPM)|  |
 |  +--------------------+    +--------------------+    +-------------------------+  |
 |                                                                   |               |
 |  +--------------------+    +--------------------+    +------------v------------+  |
 |  | Stress Classifier  | <- |  RMSSD Calculator  | <- |  30-Beat Circular       |  |
 |  | (T1=40ms, T2=25ms) |    |  (Rolling Window)  |    |  RR Interval Buffer     |  |
 |  +--------------------+    +--------------------+    +-------------------------+  |
 +----------------------------------------|------------------------------------------+
                                          |
 +----------------------------------------v------------------------------------------+
 |                             PRESENTATION LAYER                                    |
 |    +--------------------------------+    +----------------------------------+     |
 |    |   2 Hz OLED Graphics UI        |    |   115200 Baud Telemetry Logger   |     |
 |    +--------------------------------+    +----------------------------------+     |
 +-----------------------------------------------------------------------------------+
```

---

## 🔌 Hardware Interface Subsystems

### 1. MAX30102 Pulse Oximeter & PPG Sensor
- **Interface**: I2C Bus, default Address `0x57` (or configured via SparkFun library driver).
- **I2C Clock Speed**: Fast Mode ($400\,\text{kHz}$).
- **Optical Configuration**:
  - LED Mode: Red + Infrared dual-channel ($ledMode = 2$).
  - Sample Rate: $100\,\text{Hz}$ ($10\,\text{ms}$ interval).
  - Sample Averaging: $4\times$ on-chip sample reduction ($sampleAverage = 4$).
  - LED Current: $60$ (approx. $12\,\text{mA}$ pulse amplitude) on IR channel, low proximity amplitude ($0x0A$) on Red channel.
  - ADC Pulse Width: $411\,\mu\text{s}$ ($18\text{-bit}$ resolution).
  - ADC Range: $4096\,\text{nA}$ full scale.

### 2. SSD1306 OLED Display
- **Interface**: I2C Bus, Address `0x3C`.
- **Resolution**: $128 \times 64$ pixels.
- **Power Mode**: Switch-Cap VCC ($SSD1306\_SWITCHCAPVCC$).
- **Update Frequency**: Throttled to $2\,\text{Hz}$ ($500\,\text{ms}$ refresh period) to minimize I2C bus traffic and maintain sample timing accuracy.

---

## 🧹 Digital Signal Processing (DSP) Pipeline

### 1st-Order Infinite Impulse Response (IIR) Low-Pass Filter

Raw optical signals exhibit noise caused by micro-motion, ambient lighting shifts, and high-frequency sensor noise. An IIR low-pass filter is implemented in floating-point arithmetic:

$$y[n] = \alpha \cdot x[n] + (1 - \alpha) \cdot y[n-1]$$

Where:
- $x[n]$: Raw IR intensity read from MAX30102 (`particleSensor.getIR()`).
- $y[n]$: Filtered IR sample (`filteredIR`).
- $\alpha = 0.24$: Smoothing coefficient.

#### Cutoff Frequency Derivation
The relationship between sample rate $f_s$, coefficient $\alpha$, and $-3\,\text{dB}$ cutoff frequency $f_c$ is governed by:

$$\cos(2\pi f_c T_s) = 1 - \frac{\alpha^2}{2(1-\alpha)}$$

For $f_s = 100\,\text{Hz}$ ($T_s = 0.01\,\text{s}$) and $\alpha = 0.24$:
$$\frac{\alpha^2}{2(1-\alpha)} = \frac{0.0576}{2(0.76)} \approx 0.03789$$
$$f_c \approx \frac{100}{2\pi} \cdot \sqrt{2 \cdot 0.03789} \approx 4.38\,\text{Hz} \approx 5\,\text{Hz}$$

This $5\,\text{Hz}$ cutoff effectively suppresses powerline noise ($50/60\,\text{Hz}$) and high-frequency electromyographic artifacts while preserving cardiac PPG systolic peaks ($1 \text{--} 3\,\text{Hz}$).

---

## 🫀 Peak Detection & Physiological Range Gate

1. **Finger Presence Gate**:
   If raw IR falls below $50,000$, finger absence is triggered. All internal sample state machines (`rrCount`, `rrHead`, `beatAvg`) are immediately reset.
2. **Beat Detection**:
   The filtered IR signal is passed to `checkForBeat((long)filteredIR)`.
3. **Range Validation**:
   Upon detecting a peak, inter-beat interval $RR$ is calculated:
   $$RR = t_{\text{peak}}[n] - t_{\text{peak}}[n-1]$$
   An interval is accepted if and only if:
   $$300\,\text{ms} \le RR \le 2000\,\text{ms}$$
   Intervals outside this window (corresponding to $< 30\,\text{BPM}$ or $> 200\,\text{BPM}$) are discarded as motion artifacts or double-counting anomalies.

---

## 🧮 HRV RMSSD & Circular Buffer Engine

### Rolling RR Interval Storage
Accepted $RR$ intervals are stored in a statically allocated circular buffer:

```
Index:    0      1      2             rrHead         RR_BUFFER_SIZE - 1 (29)
       +------+------+------+   ...   +------+   ...   +------+
rrBuffer| 812  | 805  | 830  |  <---  |  --  |         | 790  |
       +------+------+------+         +------+         +------+
```

- Buffer Capacity: $N_{\text{max}} = 30$ samples ($\approx 30 \text{--} 45$ seconds of continuous heart rate observation).
- Overwrite Behavior: When `rrCount >= 30`, oldest samples are overwritten seamlessly.

### RMSSD Mathematical Formula

$$\text{RMSSD} = \sqrt{ \frac{1}{N - 1} \sum_{i=1}^{N-1} \left( RR_{i+1} - RR_{i} \right)^2 }$$

Where:
1. $N = \min(\text{rrCount}, 30)$.
2. Ordered sequence $\{RR_0, RR_1, \dots, RR_{N-1}\}$ is dynamically reconstructed from circular head pointer `rrHead`.
3. $RR_{i+1} - RR_{i}$ represents successive interval differences in milliseconds.

---

## 🧠 Autonomic Stress Classifier Matrix

Stress classification maps RMSSD values to sympathetic/parasympathetic dominance states based on established clinical ranges:

| State | RMSSD Boundary | Physiological Interpretation | OLED Label |
| :--- | :--- | :--- | :--- |
| **RELAXED** | $\text{RMSSD} > 40.0\,\text{ms}$ | High vagal tone, parasympathetic dominance. | Inverted `Relaxed` |
| **MODERATE** | $25.0\,\text{ms} < \text{RMSSD} \le 40.0\,\text{ms}$ | Balanced / mild sympathetic activation. | Inverted `Moderate` |
| **HIGH STRESS** | $\text{RMSSD} \le 25.0\,\text{ms}$ | Suppressed vagal tone, elevated sympathetic tone. | Inverted `High Stress` |
| **MEASURING** | $\text{rrCount} < 2$ | Insufficient sample history to compute RMSSD. | Inverted `Measuring...` |

---

## 🔄 System State Machine Logic

```mermaid
stateDiagram-v2
    [*] --> HardwareInit
    HardwareInit --> SensorCheck: Init OLED & I2C
    SensorCheck --> ErrorState: MAX30102 Not Found
    SensorCheck --> FingerWait: Sensor Found @ 100Hz
    
    ErrorState --> ErrorState: Display Error & Halt
    
    FingerWait --> FingerWait: Raw IR < 50,000
    FingerWait --> Sampling: Raw IR >= 50,000
    
    Sampling --> FingerWait: Finger Removed
    Sampling --> FilterPPG: Read Raw IR (100 Hz)
    FilterPPG --> BeatDetect: Apply IIR LPF (alpha=0.24)
    
    BeatDetect --> Sampling: No Peak Detected
    BeatDetect --> ValidateRR: Peak Detected
    
    ValidateRR --> Sampling: RR < 300ms or RR > 2000ms
    ValidateRR --> UpdateMetrics: Valid RR Interval
    
    UpdateMetrics --> ComputeRMSSD: Store in Circular Buffer
    ComputeRMSSD --> ClassifyStress: RMSSD Math Engine
    ClassifyStress --> RefreshDisplay: Update OLED @ 2 Hz & Serial Log
    RefreshDisplay --> Sampling: Maintain ~10ms Delay
```

---

## 💾 Memory & Resource Allocation Model

The application strictly avoids dynamic memory allocation (`malloc`, `free`, `new`, `delete`) inside execution paths to prevent heap fragmentation on microcontroller targets like ATmega328P.

### Static RAM Memory Map

| Variable Symbol | Type | Size (Bytes) | Description |
| :--- | :--- | :--- | :--- |
| `rrBuffer` | `float[30]` | 120 B | Circular buffer for 30 RR intervals. |
| `rateBuffer` | `byte[4]` | 4 B | Rolling 4-beat average buffer. |
| `display` | `Adafruit_SSD1306` | ~1024 B | Display frame buffer ($128 \times 64 / 8$). |
| `particleSensor` | `MAX30105` | ~128 B | Sensor registers & configuration object. |
| `filteredIR` | `float` | 4 B | IIR LPF accumulation variable. |
| **Total Dynamic Overhead** | -- | **~1.3 KB** | Fits easily within 2KB RAM (Arduino Uno) & 320KB (ESP32). |

---

## ⏱️ Execution & Timing Profile

```
+--------------------------------------------------------------------------+
| 100 Hz Sampling Loop Iteration (10 ms period)                             |
|                                                                          |
| [1. Read Sensor] -> [2. IIR LPF] -> [3. Peak Gate] -> [4. RR Calculation] |
|   (~1.2 ms)           (~0.1 ms)       (~0.4 ms)         (~0.3 ms)        |
|                                                                          |
| [5. OLED Refresh (every 500 ms)]                                         |
|   (~15 ms execution time via Fast I2C)                                    |
|                                                                          |
| [6. Delay (10 ms maintainer)]                                            |
+--------------------------------------------------------------------------+
```
EOF
