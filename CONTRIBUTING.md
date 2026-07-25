# Contributing Guidelines — Edge-Based HRV Monitoring

Thank you for your interest in contributing to **Edge-Based Heart Rate Variability Monitoring**! We welcome contributions from hardware engineers, biomedical developers, firmware enthusiasts, and open-source contributors.

---

## 📜 Code of Conduct

By participating in this project, you agree to foster an open, welcoming, and professional environment. Treat all contributors with respect regardless of experience level, background, or hardware expertise.

---

## 🔄 Contribution Workflow

1. **Fork the Repository**: Create your personal copy of the repository on GitHub.
2. **Create a Feature Branch**:
   ```bash
   git checkout -b feature/adaptive-thresholding
   ```
3. **Make & Test Changes**: Implement code updates and verify against hardware or synthetic harness.
4. **Commit Changes**: Follow Conventional Commit specifications (see below).
5. **Push to Fork & Submit PR**: Open a Pull Request against the `main` branch.

---

## 📝 Commit Message Formatting

We strictly enforce **Conventional Commits** to keep git history clean and automate changelog generation:

```
<type>(<scope>): <short descriptive summary>

[optional body describing technical motivation and changes]
```

### Supported Types
- `feat`: A new algorithm, sensor driver, or UI capability (e.g., `feat(dsp): add notch filter for 50Hz mains noise`).
- `fix`: Bug fix in peak detection, buffer pointers, or display drawing.
- `docs`: Documentation updates, architecture diagrams, or comments.
- `refactor`: Code restructures that do not alter external functionality.
- `perf`: Optimizations reducing RAM usage or loop execution time.
- `chore`: Maintenance updates to build scripts or configuration files.

### Example
```bash
git commit -m "feat(hrv): add frequency-domain LF/HF ratio calculation stub"
```

---

## 🔬 Hardware Verification Protocol

Any Pull Request modifying `hrv_stress_monitor.ino`, DSP filter parameters, peak detection, or RMSSD mathematical calculations **must** pass the following verification checks:

1. **Compilation Check**: Must compile cleanly for both **ESP32** and **Arduino Uno** without compiler warnings.
2. **Finger Presence Gate Verification**: Verify sensor returns to zeroed state when finger is removed (`rawIR < 50000`).
3. **Physiological Boundary Gate Check**: Verify beats outside 300 ms -- 2000 ms range are rejected.
4. **Memory Footprint Audit**: Ensure no dynamic memory (`malloc`, `realloc`, `new`) is introduced into the loop path.

---

## 📋 Pull Request Template

When submitting a PR, please copy and fill out the following template:

```markdown
## Description
Briefly describe the changes introduced in this PR.

## Type of Change
- [ ] Bug fix (non-breaking change fixing an issue)
- [ ] New feature (non-breaking change adding functionality)
- [ ] Breaking change (fix or feature causing existing behavior to change)
- [ ] Documentation update

## Hardware Tested
- [ ] ESP32 Dev Board
- [ ] Arduino Uno / Nano
- [ ] STM32 Blue Pill
- [ ] Synthetic PPG Simulator

## Checklist
- [ ] Code compiles without warnings.
- [ ] Tested with physical MAX30102 sensor or synthetic harness.
- [ ] Follows project commit formatting guidelines.
- [ ] Documentation updated accordingly.
```
EOF
