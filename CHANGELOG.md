# Changelog — Edge-Based Heart Rate Variability Monitoring

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Planned
- Bluetooth Low Energy (BLE) Heart Rate & HRV Profile service integration.
- Frequency-domain HRV metrics (LF, HF, LF/HF ratio via FFT).
- Edge Machine Learning classifier model for multi-state stress detection.

---

## [0.1.0] - 2026-04-13

### Added
- **MAX30102 PPG Optical Sensor Driver Integration**: Dual-channel IR & Red light sampling configured at $100\,\text{Hz}$ via fast $400\,\text{kHz}$ I2C interface.
- **1st-Order IIR Low-Pass Filter**: Digital filtering pipeline with cutoff frequency $f_c \approx 5\,\text{Hz}$ ($\alpha = 0.24$) for noise and artifact suppression.
- **SparkFun Beat Detection & Range Gate**: Physiological inter-beat gating validating intervals between $300\,\text{ms}$ ($200\,\text{BPM}$) and $2000\,\text{ms}$ ($30\,\text{BPM}$).
- **Rolling 4-Beat Heart Rate Average**: Real-time smoothing of instant heart rate display.
- **30-Sample Circular Buffer**: Memory-efficient static array storing up to 30 consecutive $RR$ intervals.
- **RMSSD HRV Calculation Engine**: Floating-point implementation of Root Mean Square of Successive Differences over circular buffer window.
- **Three-Tier Autonomic Stress Classifier**:
  - `Relaxed`: $\text{RMSSD} > 40.0\,\text{ms}$
  - `Moderate`: $25.0\,\text{ms} < \text{RMSSD} \le 40.0\,\text{ms}$
  - `High Stress`: $\text{RMSSD} \le 25.0\,\text{ms}$
- **SSD1306 OLED UI Renderer**: Real-time $2\,\text{Hz}$ screen layout showing Heart Rate (BPM), RMSSD (ms), highlighted stress badge, and buffer sample count.
- **Serial Telemetry Logger**: $115200\,\text{Baud}$ structured output displaying live $RR$ intervals, heart rate, RMSSD metrics, and classification state.
- **Finger Detection Safety Gate**: Automatic system buffer reset when raw IR drops below $50,000$.
EOF
