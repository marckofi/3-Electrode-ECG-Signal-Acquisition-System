# 3-Electrode-ECG-Signal-Acquisition-System
1-lead ECG acquisition system using three electrodes, featuring signal conditioning via an AD620 instrumentation amplifier alongside Sallen-Key and Bainter Notch active filtering stages


---

##  Project Overview
This project presents the design and implementation of an analog front-end for electrocardiogram (ECG) acquisition. The system isolates, amplifies, and filters biopotential signals from the human heart using a single-lead configuration with three electrodes (Left Arm, Right Arm, and Left Leg Reference).

### Key Features
* **High-Impedance Input Stage:** instrumentation amplifier AD620 ($A_v \approx 34$).
* **High-pass filtering**:  High-pass active filter stage ($f_c = 0.5\text{ Hz}$) using Sallen-Key second order filter.
* **Power-Line Interference Rejection:** Active Bainter Notch filter tuned to $60\text{ Hz}$ ($A_v = 1$).
* **Low-pass filtering:**  Low-pass active filter stage ($f_c = 40\text{ Hz}$, $A_v = 1$) using Sallen-Key second order filter.
* **Output Amplification Stage:** Non-inverting amplifier for final gain adjustment ($A_v \approx 56$).
* **Total System Gain:** $\approx 1904$ ($\approx 65.6\text{ dB}$).

---

##  System Architecture

### Block Diagram
![ECG Block Diagram](images/BlockDiagram.jpeg)
*Figure 1*



### Signal Processing Chain
1. **Protection Circuit:** Input protection and patient isolation interface connected to electrodes A, B, and C (GND reference).
2. **Instrumentation Amplifier ($A_v \approx 34$):** Amplifies the differential biopotential signal while attenuating common-mode noise.
3. **High-Pass Filter ($f_c = 0.5\text{ Hz}$):** Removes DC offset voltages caused by electrode-skin polarization.
4. **Notch Filter ($f_c = 60\text{ Hz}$):** Attenuates $60\text{ Hz}$ power-line noise.
5. **Low-Pass Filter ($f_c = 40\text{ Hz}$):** Limits bandwidth to suppress high-frequency muscle noise (EMG artifacts).
6. **Non-Inverting Amplifier ($A_v \approx 56$):** Scales the conditioned ECG signal to line level for ADC acquisition.

---

##  Hardware & Tools

* **Op-Amps:** TL081 / TL084  and AD620 (Dual-supply configuration +- 9V)
* **Resistors and Capacitors:** Ceramic Capacitors and Carbon Resistors 1/4 W
* **Electrodes:** Standard Ag/AgCl disposable surface electrodes
* **Schematics and simulation:** Tina / KiCad 10
* **Data  Visualization:**  Oscilloscope

---

##  Results & Validation


### Experimental Signal Output

<p align="center">
  <img src="images/OscSignal.png" alt="ECG Signal Acquisition Block Diagram" width="60%">
</p>

*Figure 2: Real-time ECG signal displaying clear P, QRS, and T wave complexes.*

### Circuito Setup
<p align="center">
  <img src="images/Circuit.png" alt="ECG Signal Acquisition Block Diagram" width="60%">
</p>

*Figure 3: Physical build of the instrumentation amplifier and filter stages.*

### Circuit Diagram 

<p align="center">
  <img src="images/CircuitoDiagram.png" alt="ECG Signal Acquisition Block Diagram" width="60%">
</p>

*Figure 3: ECG circuit diagram*





---

