
# PVT Analysis and Common Mode Rejection Ratio

## Overview

The proposed ultra-low-power, low-noise capacitive cross-coupled preamplifier was evaluated under different operating conditions to investigate its robustness and common-mode noise rejection capabilities.

Process, Voltage and Temperature (PVT) analysis was performed to evaluate the consistency of amplifier performance under manufacturing and environmental variations.

Common Mode Rejection Ratio (CMRR) analysis was performed to evaluate the ability of the differential preamplifier to suppress unwanted common-mode signals and interference.

Both analyses are essential for evaluating analog front-end circuits intended for biomedical signal acquisition.

---

## 1. Process, Voltage and Temperature (PVT) Analysis

PVT analysis is an important verification technique in analog integrated circuit design. It evaluates the performance of a circuit under variations in semiconductor manufacturing, supply voltage and operating temperature.

These variations influence MOSFET characteristics such as:

- Threshold voltage.
- Carrier mobility.
- Transconductance.
- Drain current.
- Output resistance.
- Leakage current.

Changes in these parameters can affect the voltage gain, bandwidth, noise performance and power consumption of the amplifier.

### 1.1 Process Variation

Process variations arise due to manufacturing tolerances during semiconductor fabrication.

The proposed preamplifier was evaluated across the following process corners:

| Process Corner | Description |
| :--- | :--- |
| TT | Typical NMOS and Typical PMOS |
| SS | Slow NMOS and Slow PMOS |
| FF | Fast NMOS and Fast PMOS |

The detailed gain, noise and power responses across these process corners are presented in the Simulation section of this repository.

### 1.2 Voltage Variation

Supply voltage variations can occur due to battery discharge, power supply fluctuations and voltage regulation limitations.

These variations can influence:

- Transistor operating regions.
- Bias current.
- Voltage headroom.
- Output voltage swing.
- Amplifier gain and bandwidth.

The proposed preamplifier operates at a nominal supply voltage of 1.8 V.

Voltage variation analysis was performed using the Cadence ADE Explorer environment to evaluate the consistency of the amplifier frequency response under different supply conditions.

### 1.3 Temperature Variation

Temperature variations affect the electrical characteristics of MOSFETs, particularly carrier mobility and threshold voltage.

The proposed preamplifier was evaluated at the following temperatures:

| Temperature | Operating Condition |
| :--- | :--- |
| 20°C | Lower temperature condition |
| 25°C | Nominal room temperature |
| 80°C | Elevated temperature condition |

Temperature analysis is particularly important for portable biomedical devices that may operate under varying environmental conditions.

---

## 2. PVT Simulation Results

![PVT Analysis](./PVT_ANALYSIS.png)

*Fig. 1: Gain variation with frequency under different temperature and supply voltage conditions.*

The frequency response of the proposed preamplifier was evaluated under different voltage and temperature conditions using Cadence ADE Explorer.

### Observations

- The amplifier maintains approximately 60 dB of mid-band gain across the evaluated conditions.
- The frequency responses closely overlap within the mid-band region.
- Variations in gain are observed near the high-frequency transition region.
- Gain peaking is observed under certain operating conditions.
- The amplifier maintains a relatively consistent mid-band response despite voltage and temperature variations.

The closed-loop capacitive feedback configuration contributes to maintaining a consistent mid-band gain.

The approximate closed-loop gain is determined by the ratio of input and feedback capacitances:

$$
A_v \approx \frac{C_{in}}{C_f}
$$

Since the closed-loop gain is primarily determined by the capacitance ratio, its sensitivity to variations in the open-loop gain of the OTA is reduced when sufficient loop gain is maintained.

The results demonstrate the robustness of the proposed preamplifier within the evaluated operating conditions.

---

## 3. Common Mode Rejection Ratio (CMRR)

Common Mode Rejection Ratio is a performance parameter that represents the ability of a differential amplifier to amplify differential input signals while rejecting signals that appear simultaneously at both input terminals.

Biomedical signals generally have very low amplitudes and are highly susceptible to external interference.

Common-mode interference may originate from:

- Power-line interference at 50 Hz or 60 Hz.
- Electromagnetic interference.
- Environmental electrical noise.
- Electrical coupling from nearby electronic equipment.
- Common-mode signals coupled through the human body.

A high CMRR is therefore desirable in biomedical analog front-end circuits.

### 3.1 Differential and Common-Mode Signals

The differential input voltage is defined as:

$$
V_d=V_{in+}-V_{in-}
$$

The common-mode input voltage is defined as:

$$
V_{cm}=\frac{V_{in+}+V_{in-}}{2}
$$

An ideal differential amplifier amplifies only the differential input signal and completely rejects the common-mode component.

However, practical amplifiers exhibit finite common-mode gain due to transistor mismatch, finite output resistance and circuit asymmetries.

### 3.2 Mathematical Expression

CMRR is defined as the ratio of differential-mode voltage gain to common-mode voltage gain.

$$
CMRR=\left|\frac{A_d}{A_{cm}}\right|
$$

Expressed in decibels:

$$
CMRR_{dB}=20\log_{10}\left|\frac{A_d}{A_{cm}}\right|
$$

Where:

- Ad represents the differential-mode voltage gain.
- Acm represents the common-mode voltage gain.

A higher CMRR indicates better rejection of common-mode interference.

---

## 4. CMRR Simulation Results

![CMRR Frequency Response](./CMRR.png)

*Fig. 2: Post-layout Common Mode Rejection Ratio variation with frequency.*

The CMRR of the proposed preamplifier was evaluated through post-layout simulation to investigate its common-mode rejection capability over a range of frequencies.

### Observations

- The CMRR gradually increases in the low-frequency region.
- The amplifier achieves a reported CMRR of approximately 75 dB.
- A relatively constant CMRR is maintained over a portion of the operating frequency range.
- The CMRR decreases at higher frequencies due to frequency-dependent circuit characteristics.
- The proposed design demonstrates effective common-mode rejection within its intended low-frequency operating region.

The reported CMRR of 75 dB corresponds to a differential-to-common-mode gain ratio of:

$$
CMRR=10^{\frac{75}{20}}
$$

$$
CMRR\approx5623
$$

This indicates that the differential-mode gain is approximately 5623 times greater than the common-mode gain at the reported CMRR value.

### 4.1 Factors Influencing CMRR

The common-mode rejection performance of the proposed amplifier depends on several circuit and layout parameters:

- Matching of differential input transistors.
- Symmetry of the differential architecture.
- Matching of active load transistors.
- Output resistance of biasing current sources.
- Matching of input and feedback capacitors.
- Physical layout symmetry.
- Parasitic capacitance and resistance.

Careful transistor sizing, device matching and symmetrical layout practices can help improve common-mode rejection performance.

---

## 5. Importance in Biomedical Applications

The proposed preamplifier is intended for amplifying weak physiological signals, including ECG, EEG and neural signals.

PVT robustness and high CMRR are important for these applications because they contribute to:

- Consistent signal amplification under varying operating conditions.
- Rejection of common-mode electrical interference.
- Reduced sensitivity to manufacturing variations.
- Reliable low-power operation.
- Preservation of weak biomedical signal information.

These characteristics are particularly desirable in portable, wearable and implantable biomedical systems.

---

## 6. Performance Summary

| Parameter | Specification / Result |
| :--- | :--- |
| Technology | 180 nm CMOS |
| Nominal Supply Voltage | 1.8 V |
| Bias Current | 250 nA |
| Process Corners | TT, SS and FF |
| Temperature Conditions | 20°C, 25°C and 80°C |
| Mid-Band Gain | 60.73 dB |
| Bandwidth | 3.66 kHz |
| CMRR | 75 dB |
| Static Power Consumption | 0.99 µW |
| Simulation Tool | Cadence Virtuoso |
| PVT Analysis Environment | ADE Explorer |

---

## 7. Conclusion

The PVT analysis demonstrates that the proposed capacitive cross-coupled preamplifier maintains a consistent mid-band gain under the evaluated process, voltage and temperature conditions.

The post-layout CMRR analysis demonstrates a common-mode rejection ratio of approximately 75 dB, indicating effective rejection of unwanted common-mode interference.

The combination of operating-condition robustness, high voltage gain, low noise and ultra-low power consumption makes the proposed architecture a promising candidate for biomedical analog front-end applications.

All reported results are based on circuit simulations and post-layout analysis.

---

[Back to Main Repository](../README.md)

