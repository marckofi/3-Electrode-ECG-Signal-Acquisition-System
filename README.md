# 3-Electrode-ECG-Signal-Acquisition-System
"1-lead ECG acquisition system using three electrodes, featuring signal conditioning via an AD620 instrumentation amplifier alongside Sallen-Key active filtering stages."

<img width="3456" height="1248" alt="Esquema ECG" src="https://github.com/user-attachments/assets/059b257c-40ac-4298-8457-fe1e7cdf1fb2" />

# 3-Electrode ECG Signal Acquisition System

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Hardware-Analog_FE-blue)](#)

Single-lead ECG acquisition system using three surface electrodes, featuring signal conditioning via a 3-op-amp instrumentation amplifier alongside Sallen-Key and Twin-T active filtering stages.

---

## 📌 Project Overview
This project presents the design and implementation of an analog front-end (AFE) for electrocardiogram (ECG) acquisition. The system isolates, amplifies, and filters biopotential signals from the human heart using a single-lead configuration with three electrodes (Left Arm, Right Arm, and Right Leg Reference).

### Key Features
* **High-Impedance Input Stage:** 3-op-amp instrumentation amplifier configuration ($A_v \approx 34$).
* **Power-Line Interference Rejection:** Active Twin-T Notch filter tuned to $60\text{ Hz}$ ($A_v = 1$).
* **Bandpass Filtering:** High-pass filter stage ($f_c = 0.5\text{ Hz}$) and Low-pass active filter ($f_c = 40\text{ Hz}$, $A_v = 1$).
* **Output Amplification Stage:** Non-inverting amplifier for final gain adjustment ($A_v \approx 56$).
* **Total System Gain:** $\approx 1904$ ($\approx 65.6\text{ dB}$).

---

## 📐 System Architecture

### Block Diagram
![ECG Block Diagram](assets/ecg_block_diagram.png)

### Signal Processing Chain
1. **Protection Circuit:** Input protection and patient isolation interface connected to electrodes A, B, and C (GND reference).
2. **Instrumentation Amplifier ($A_v \approx 34$):** Amplifies the differential biopotential signal while attenuating common-mode noise.
3. **High-Pass Filter ($f_c = 0.5\text{ Hz}$):** Removes DC offset voltages caused by electrode-skin polarization.
4. **Notch Filter ($f_c = 60\text{ Hz}$):** Attenuates $60\text{ Hz}$ power-line interference.
5. **Low-Pass Filter ($f_c = 40\text{ Hz}$):** Limits bandwidth to suppress high-frequency muscle noise (EMG artifacts).
6. **Non-Inverting Amplifier ($A_v \approx 56$):** Scales the conditioned ECG signal to line level for ADC acquisition.

---

## 🛠️ Hardware & Tools

* **Op-Amps:** TL084 / LM324 (Dual-supply configuration)
* **Electrodes:** Standard Ag/AgCl disposable surface electrodes
* **Simulation & Schematics:** LTspice / KiCad 9
* **Data Processing / Visualization:** Python (NumPy, Matplotlib) / Oscilloscope

---

## 📊 Results & Validation

### Simulated Frequency Response
![Bode Plot](assets/simulation_bode.png)
*Figure 1: AC Sweep simulation showing high-pass, low-pass, and 60Hz notch attenuation characteristics.*

### Experimental Signal Output
![ECG Signal Output](assets/ecg_oscilloscope_result.png)
*Figure 2: Real-time ECG signal displaying clear P, QRS, and T wave complexes.*

---

