
# Simulation Results and Performance Analysis

## Overview

The proposed ultra-low-power, low-noise capacitive cross-coupled preamplifier was designed using 180 nm CMOS technology and simulated in Cadence Virtuoso using the ADE-L environment.

Pre-layout and post-layout simulations were performed to evaluate the frequency response, voltage gain, bandwidth, input-referred noise and power consumption of the proposed architecture.

Process corner analysis was also performed to evaluate the robustness of the design under manufacturing variations.

---

## 1. Simulation Environment

| Parameter | Specification |
| :--- | :--- |
| Technology | 180 nm CMOS |
| Design Tool | Cadence Virtuoso |
| Simulation Environment | ADE-L |
| Supply Voltage | 1.8 V |
| Bias Current | 250 nA |
| Architecture | Two-stage telescopic OTA |
| Feedback Configuration | Capacitive cross-coupled feedback |
| Process Corners | TT, SS and FF |
| Simulation Types | AC, Noise and Power Analysis |

---

## 2. AC Frequency Response

### Pre-Layout vs Post-Layout Gain

![Gain Frequency Response](./Fig_1.png)

*Fig. 1: Comparison of pre-layout and post-layout voltage gain with frequency.*

AC analysis was performed to evaluate the frequency response of the proposed closed-loop preamplifier.

The voltage gain in decibels is expressed as:

$$
A_v(dB)=20\log_{10}\left|\frac{V_{out}}{V_{in}}\right|
$$

The frequency response exhibits three major regions:

- **Low-frequency region:** The gain gradually increases due to the high-pass characteristic established by the feedback capacitor and PMOS pseudo-resistor.
- **Mid-band region:** The amplifier maintains a nearly constant voltage gain.
- **High-frequency region:** The gain decreases due to the frequency limitations of the OTA and circuit capacitances.

### Observations

- The proposed preamplifier achieves a reported mid-band gain of 60.73 dB.
- The reported bandwidth is 3.66 kHz.
- The pre-layout and post-layout frequency responses closely follow each other.
- The small variation between the responses indicates limited degradation in gain due to layout parasitics.

The high mid-band gain enables the amplification of weak physiological signals for subsequent signal processing.

---

## 3. Gain Variation Across Process Corners

![Gain Process Corner Analysis](./Fig_2.png)

*Fig. 2: Variation of voltage gain with frequency across different process corners.*

Process corner analysis was performed to investigate the effect of semiconductor manufacturing variations on the performance of the proposed preamplifier.

The following process corners were considered:

| Process Corner | Description |
| :--- | :--- |
| TT — Typical-Typical | NMOS and PMOS devices exhibit nominal characteristics |
| SS — Slow-Slow | NMOS and PMOS devices exhibit slower characteristics |
| FF — Fast-Fast | NMOS and PMOS devices exhibit faster characteristics |

Process variations affect transistor parameters such as threshold voltage, carrier mobility, transconductance and output resistance. These variations can influence the gain and frequency response of analog circuits.

### Observations

- The amplifier maintains approximately 60 dB of mid-band gain across the evaluated process corners.
- Minor variations are observed in the low-frequency and high-frequency regions.
- The mid-band frequency responses remain closely aligned.
- The capacitive feedback configuration contributes to maintaining a consistent closed-loop gain.

The results demonstrate that the proposed architecture maintains its gain performance across the evaluated manufacturing process variations.

---

## 4. Input-Referred Noise Analysis

### Pre-Layout vs Post-Layout Noise

![Input Referred Noise Comparison](./Fig_3.png)

*Fig. 3: Comparison of pre-layout and post-layout input-referred noise with frequency.*

Noise performance is a critical design consideration in biomedical amplifiers because physiological signals often have amplitudes in the microvolt range.

Input-referred noise represents the equivalent noise voltage at the amplifier input that would produce the observed output noise.

The input-referred voltage noise spectral density can be expressed as:

$$
S_{v,in}(f)=\frac{S_{v,out}(f)}{|A_v(f)|^2}
$$

The input-referred noise amplitude spectral density is:

$$
e_{n,in}(f)=\sqrt{S_{v,in}(f)}
$$

The major sources of noise in CMOS analog circuits include:

- Flicker noise.
- Thermal noise.
- Noise contributions from active load transistors.
- Noise contributions from biasing circuitry.

### Observations

- Higher noise is observed at low frequencies, where flicker noise is significant.
- The noise decreases as frequency increases through the low-frequency region.
- The pre-layout and post-layout noise responses exhibit closely matching characteristics.
- A rise in input-referred noise is observed in the higher-frequency region.

The proposed OTA architecture and capacitive feedback network contribute to the overall noise performance of the preamplifier.

---

## 5. Input-Referred Noise Across Process Corners

![Input Referred Noise Process Corners](./Fig_4.png)

*Fig. 4: Variation of input-referred noise with frequency across TT, SS and FF process corners.*

Noise analysis was performed across different process corners to evaluate the influence of manufacturing variations on the noise characteristics of the proposed design.

Changes in transistor transconductance, threshold voltage and device characteristics influence the noise generated by MOSFETs.

### Observations

- The input-referred noise varies across the evaluated process corners.
- The noise responses remain relatively close over portions of the mid-frequency region.
- More noticeable variations are observed in the higher-frequency region.
- The proposed preamplifier maintains relatively low input-referred noise over its intended operating region.

This analysis helps evaluate the suitability of the proposed architecture for low-noise biomedical signal acquisition under manufacturing variations.

---

## 6. Noise Spectral Density Analysis

![Noise Density Across Process Corners](./Fig_5.png)

*Fig. 5: Variation of noise spectral density across different process corners.*

Noise spectral density describes the distribution of noise power with respect to frequency and is expressed in V²/Hz.

Unlike noise amplitude spectral density, which is expressed in V/√Hz, noise power spectral density represents the squared noise voltage per unit bandwidth.

The relationship between the two quantities is:

$$
S_v(f)=e_n^2(f)
$$

The total RMS noise voltage over a specified frequency band can be calculated as:

$$
V_{n,rms}=\sqrt{\int_{f_L}^{f_H}S_v(f)\,df}
$$

### Reported Noise Density Values

| Frequency | Noise Spectral Density |
| :--- | :--- |
| 10 Hz | 52.8852 pV²/Hz |
| 20.21 kHz | 425.992 fV²/Hz |
| 1 MHz | 84.1644 aV²/Hz |

### Observations

- Noise spectral density is comparatively higher in the low-frequency region.
- Noise density decreases significantly with increasing frequency in the plotted response.
- Variations in noise density are observed across the TT, SS and FF process corners.
- The reported low-frequency noise density is an important performance metric for biomedical signal acquisition.

Low-noise operation is essential for preserving weak physiological signals during amplification.

---

## 7. Dynamic Power Dissipation

![Dynamic Power Dissipation](./Fig_6.png)

*Fig. 6: Dynamic power dissipation of the proposed preamplifier across process corners.*

Power consumption is a major design constraint in portable, wearable and implantable biomedical devices.

The proposed preamplifier is designed to operate with a supply voltage of 1.8 V and a bias current of 250 nA.

The instantaneous power consumption is expressed as:

$$
P(t)=V_{DD}I_{DD}(t)
$$

The average power consumption over a time interval T is:

$$
P_{avg}=\frac{1}{T}\int_0^T P(t)\,dt
$$

The static power consumption is expressed as:

$$
P_{static}=V_{DD}I_{DC}
$$

### Observations

- The dynamic power response exhibits periodic variations with time.
- Power dissipation was evaluated across the TT, SS and FF process corners.
- The proposed preamplifier achieves a reported static power consumption of 0.99 µW.
- The low-power architecture is suitable for applications with stringent power constraints.

The low power consumption is supported by the split-length transistor technique, reduced biasing overhead and gain enhancement through cross-coupled PMOS active loads.

---

## 8. Overall Performance Summary

| Performance Parameter | Achieved Value |
| :--- | :--- |
| CMOS Technology | 180 nm |
| Supply Voltage | 1.8 V |
| Bias Current | 250 nA |
| Mid-Band Gain | 60.73 dB |
| Bandwidth | 3.66 kHz |
| Static Power Consumption | 0.99 µW |
| Common Mode Rejection Ratio (CMRR) | 75 dB |
| Noise Density at 10 Hz | 52.89 pV²/Hz |
| Total Harmonic Distortion (THD) | 0.378452% |
| Noise Efficiency Factor (NEF) | 8.802 |
| OTA Core Layout Area | 0.065 mm² |
| Process Corners Evaluated | TT, SS and FF |

The above values represent the overall simulation performance reported for the proposed design. Some parameters are evaluated in other sections of the project.

---

## 9. Key Findings

- High mid-band voltage gain of 60.73 dB.
- Ultra-low static power consumption of 0.99 µW.
- Low reported noise spectral density.
- Closely matching pre-layout and post-layout responses.
- Consistent mid-band gain across the evaluated process corners.
- Limited degradation in the plotted gain response after physical layout.
- Suitability for low-power biomedical analog front-end applications.

---

## 10. Conclusion

The simulation results demonstrate that the proposed capacitive cross-coupled preamplifier achieves a combination of high voltage gain, low noise and ultra-low power consumption using 180 nm CMOS technology.

The close agreement between pre-layout and post-layout simulation results indicates that the physical implementation preserves the principal characteristics of the proposed architecture.

Process corner analysis further demonstrates consistent mid-band gain under the evaluated manufacturing variations.

The proposed architecture is intended for biomedical applications such as ECG, EEG, neural recording, cochlear implants and portable healthcare monitoring systems.

All reported performance parameters are obtained through circuit simulations and are not fabricated silicon measurements.

---

[Back to Main Repository](../README.md)

