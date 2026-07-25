# Development & Build Specification — Edge-Based HRV Monitoring

This document provides setup instructions, dependency requirements, build and flash commands, debugging procedures, and hardware testing workflows for developer environments.

---

## 🛠️ Environment Prerequisites

You can build and deploy this firmware using either **PlatformIO** (recommended for professional development) or **Arduino IDE**.

### Supported Hardware Targets
- **ESP32** (NodeMCU, ESP32 WROOM-32, ESP32-S3)
- **Arduino** (Uno R3/R4, Nano, Mega 2560)
- **STM32** (STM32F103C8T6 "Blue Pill" via STM32duino core)

---

## 📦 Library Dependencies

| Library Name | Version | Header File | Source / Maintainer |
| :--- | :--- | :--- | :--- |
| **SparkFun MAX3010x Sensor Library** | `>= 1.1.2` | `MAX30105.h`, `heartRate.h` | [SparkFun](https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library) |
| **Adafruit SSD1306** | `>= 2.5.7` | `Adafruit_SSD1306.h` | [Adafruit](https://github.com/adafruit/Adafruit_SSD1306) |
| **Adafruit GFX Library** | `>= 1.11.5` | `Adafruit_GFX.h` | [Adafruit](https://github.com/adafruit/Adafruit_GFX_Library) |
| **Wire** | (Built-in) | `Wire.h` | Arduino Core |

---

## 🚀 Development via PlatformIO (Recommended)

PlatformIO provides reproducible builds, automatic dependency resolution, and multi-target compilation.

### 1. File Structure for PlatformIO
To use PlatformIO, organize or symlink the code into the standard directory structure:

```
├── platformio.ini
└── src/
    └── main.cpp   (or hrv_stress_monitor.ino)
```

### 2. Sample `platformio.ini` Configuration

```ini
[platformio]
default_envs = esp32dev

[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
lib_deps =
    sparkfun/SparkFun MAX3010x Pulse and Proximity Sensor Library@^1.1.2
    adafruit/Adafruit SSD1306@^2.5.7
    adafruit/Adafruit GFX Library@^1.11.5

[env:uno]
platform = atmelavr
board = uno
framework = arduino
monitor_speed = 115200
lib_deps =
    sparkfun/SparkFun MAX3010x Pulse and Proximity Sensor Library@^1.1.2
    adafruit/Adafruit SSD1306@^2.5.7
    adafruit/Adafruit GFX Library@^1.11.5
```

### 3. PlatformIO CLI Commands

- **Compile Project**:
  ```bash
  pio run
  ```
- **Upload to Target Board**:
  ```bash
  pio run -t upload
  ```
- **Open Serial Monitor**:
  ```bash
  pio device monitor -b 115200
  ```
- **Build & Upload for specific environment**:
  ```bash
  pio run -e esp32dev -t upload
  ```

---

## 💻 Development via Arduino IDE

### 1. Install Libraries
1. Open Arduino IDE 2.x.
2. Go to **Sketch** $\rightarrow$ **Include Library** $\rightarrow$ **Manage Libraries...** (`Ctrl + Shift + I`).
3. Search and install:
   - `SparkFun MAX3010x`
   - `Adafruit SSD1306`
   - `Adafruit GFX`

### 2. Configure Board & Port
1. Select your target microcontroller under **Tools** $\rightarrow$ **Board**.
2. Set CPU frequency (if ESP32) to **240 MHz** or **160 MHz**.
3. Select your serial USB port under **Tools** $\rightarrow$ **Port**.

### 3. Upload & Monitor
1. Click **Verify** (`Ctrl + R`) to check compilation.
2. Click **Upload** (`Ctrl + U`) to flash the firmware.
3. Open **Serial Monitor** (`Ctrl + Shift + M`) and set baud rate to **115200**.

---

## 🔍 Serial Debugging & Waveform Plotting

### Using Arduino Serial Plotter
The firmware outputs low-pass filtered signal values and beat events to the serial line. To view the live Photoplethysmogram (PPG) pulse wave:

1. Open **Tools** $\rightarrow$ **Serial Plotter** (`Ctrl + Shift + L`).
2. Ensure baud rate is set to **115200**.
3. Observe systolic PPG peaks and heart rate pulse waveforms in real time.

```
       Systolic Peak
          / \
         /   \      Dicrotic Notch
        /     \     /\
       /       \___/  \
______/                \______ Baseline
```

---

## 🧪 Synthetic PPG Testing Harness

When hardware is unavailable, test signal processing logic using a synthetic PPG signal generator in code:

```cpp
// Synthetic 1 Hz (60 BPM) PPG generator for bench testing
long generateSyntheticPPG(unsigned long tMs) {
  float tSec = tMs / 1000.0f;
  float heartRateHz = 1.0f; // 60 BPM
  float phase = fmod(tSec * heartRateHz, 1.0f);
  
  // Model PPG waveform as sum of two Gaussians (systolic + diastolic wave)
  float systolic  = exp(-pow(phase - 0.2f, 2) / 0.005f) * 40000.0f;
  float diastolic = exp(-pow(phase - 0.45f, 2) / 0.008f) * 15000.0f;
  
  return (long)(60000 + systolic + diastolic); // Offset above 50,000 threshold
}
```

---

## 📏 Code Style & Embedded Guidelines

1. **PROGMEM Strings**: Wrap literal serial strings in `F()` macro (e.g., `Serial.println(F("Ready"))`) to conserve SRAM on AVR platforms.
2. **Explicit Data Types**: Use `<stdint.h>` types (`uint8_t`, `int16_t`, `uint32_t`) for unambiguous variable sizes.
3. **No Dynamic Memory**: Never allocate memory dynamically (`malloc` / `new`) in processing loops.
4. **Const Correctness**: Mark non-modifying functions and fixed parameters as `const`.
EOF
