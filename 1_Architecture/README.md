
# 01. Architecture Design

## Overview

The proposed architecture is an ultra-low-power, low-noise capacitive cross-coupled preamplifier designed for biomedical signal acquisition using 180 nm CMOS technology.

Biomedical signals such as ECG, EEG and neural signals have very low amplitudes and are highly susceptible to noise and interference. The proposed preamplifier addresses these challenges through a combination of gain enhancement, noise suppression and low-power circuit design techniques.

## 1. Closed-Loop Preamplifier Architecture

![Preamplifier Architecture](./opamp.png)

*Fig. 1: Closed-loop capacitive cross-coupled preamplifier architecture.*

The preamplifier consists of a two-stage Operational Transconductance Amplifier (OTA) configured with a capacitive cross-coupled feedback network.

The major components of the architecture are:

- **Input capacitance (Cin):** Couples the biomedical input signal to the amplifier.
- **Feedback capacitance (Cf):** Determines the closed-loop mid-band gain.
- **PMOS pseudo-resistors:** Provide extremely high resistance without requiring large conventional resistors.
- **Load capacitance (CL):** Represents the capacitive load at the output.
- **Two-stage OTA:** Provides signal amplification and improved output voltage swing.

The feedback capacitor and pseudo-resistor establish a high-pass characteristic that rejects DC components while allowing low-frequency biomedical signals within the operating band to pass through.

The approximate mid-band gain is given by:

$$
A_v = \frac{C_{in}}{C_f}
$$

The capacitive cross-coupling technique also enhances the effective transconductance of the amplifier.

$$
G_{m,eff} = (1+A)g_m
$$

where,

$$
A = \frac{C_f}{C_f+C_{gs}}
$$

Here, Cgs represents the parasitic gate-to-source capacitance of the input transistor.

---

## 2. Conventional Telescopic OTA

![Conventional Telescopic OTA](./GeneralOTA.png)

*Fig. 2: Conventional two-stage telescopic OTA architecture.*

The conventional telescopic OTA serves as the reference architecture for the proposed design.

It consists of two amplification stages.

### First Stage — Telescopic OTA

- NMOS differential input pair.
- NMOS cascode transistors.
- PMOS active cascode loads.
- Biasing circuitry to establish the required operating current.

The first stage provides high voltage gain through increased output resistance.

### Second Stage — Push-Pull Amplifier

The second stage employs a push-pull amplifier configuration to improve the output voltage swing and contribute to the overall voltage gain.

Although the conventional telescopic architecture provides high gain, transistor stacking and additional biasing requirements introduce voltage headroom constraints.

These limitations motivate the modifications introduced in the proposed architecture.

---

## 3. Proposed Telescopic OTA Architecture

![Proposed Telescopic OTA](./propose_ota.jpeg)

*Fig. 3: Proposed two-stage telescopic OTA with split-length transistors and cross-coupled PMOS active loads.*

The proposed OTA modifies the conventional telescopic architecture to achieve high gain while maintaining low power consumption.

### Stage 1 — Enhanced Telescopic OTA

Transistors M1–M8 constitute the first amplification stage.

The major modifications are:

- Replacement of conventional input cascode configurations with split-length transistors.
- Cross-coupling of PMOS active load transistors M7 and M8.
- Reduction of additional biasing requirements.
- Enhancement of effective transconductance and output resistance.

### Stage 2 — Push-Pull Amplifier

Transistors M9–M12 constitute the second amplification stage.

The second stage provides:

- Improved output voltage swing.
- Additional voltage gain.
- Differential output amplification.

The combination of these two stages enables the OTA to achieve high amplification while operating under a limited power budget.

---

## 4. Split-Length Transistor Technique

![Split-Length Transistor Technique](./split.png)

*Fig. 4: Implementation of the split-length transistor technique.*

In the proposed architecture, a transistor having width W and length L is divided into two series-connected transistors with the same width and individual channel lengths L1 and L2.

$$
L = L_1 + L_2
$$

Both transistor gates are connected to the input signal, eliminating the requirement for a separate cascode gate bias in this configuration.

The effective transconductance is expressed as:

$$
g_m = g_{m1}+g_{m2}
$$

### Advantages

- Reduced biasing overhead.
- Improved suitability for low-voltage operation.
- Enhanced effective transconductance.
- Support for indirect frequency compensation.
- Improved suitability for low-power analog circuits.

However, the split-length configuration can reduce output resistance compared with a conventional cascode arrangement, since one of the devices operates in the triode region.

To compensate for this limitation, a cross-coupled PMOS active load is incorporated into the proposed OTA.

---

## 5. Cross-Coupled PMOS Active Load

The PMOS active load transistors M7 and M8 are cross-coupled to the opposite output nodes of the first amplification stage.

This configuration introduces controlled positive feedback, which increases the effective output resistance of the OTA and consequently enhances its voltage gain.

![Small-Signal Equivalent Circuit](./eq.png)

*Fig. 5: Small-signal equivalent circuit illustrating the negative conductance introduced by cross-coupling.*

The positive feedback introduced by the cross-coupled load is represented by a negative conductance in the small-signal equivalent circuit.

The voltage gain of the simplified differential amplifier is given by:

$$
A_v = \frac{g_{m1}}{g_{o1}+g_{o2}-g_{m2}}
$$

The effective output resistance of the proposed telescopic OTA is expressed as:

$$
R_{out,new} =
\frac{1}{\frac{1}{R_N}+\frac{1}{R_P}-g_{m7}}
$$

where,

$$
R_N = g_{m3}r_{o3}r_{o1}
$$

$$
R_P = g_{m5}r_{o5}r_{o7}
$$

The negative conductance reduces the effective output conductance, thereby increasing the output resistance and voltage gain without requiring a corresponding increase in bias current.

The cross-coupling strength must be appropriately designed to maintain stable circuit operation.

### Advantages

- Enhanced output resistance.
- Increased voltage gain.
- Reduced additional biasing requirements.
- Gain enhancement without increasing the bias current.

---

## 6. Overall Voltage Gain

The overall voltage gain of the proposed two-stage OTA is expressed as:

$$
A_v =
\frac{g_{m1}+g_{m2}}
{\frac{1}{R_N}+\frac{1}{R_P}-g_{m7}}
\times g_{m9}(r_{o9}\parallel r_{o10})
$$

The first term represents the gain of the enhanced telescopic OTA, while the second term represents the gain of the push-pull output stage.

The proposed architecture combines transconductance enhancement and output resistance enhancement to achieve high voltage gain under low-power operating conditions.

---

## 7. Conventional vs Proposed Architecture

| Parameter | Conventional OTA | Proposed OTA |
| :--- | :--- | :--- |
| Input stage | Conventional cascode | Split-length transistors |
| Active load | Conventionally biased PMOS load | Cross-coupled PMOS load |
| Biasing overhead | Higher | Reduced |
| Gain enhancement | Cascode output resistance | Enhanced transconductance and positive feedback |
| Output stage | Push-pull amplifier | Push-pull amplifier |
| Voltage headroom | Conventional stacking constraints | Reduced biasing constraints |
| Design objective | High voltage gain | High gain with low power consumption |

---

## 8. Key Design Techniques

| Design Technique | Purpose |
| :--- | :--- |
| Split-length transistors | Transconductance enhancement and reduced biasing overhead |
| Cross-coupled PMOS load | Output resistance and gain enhancement |
| Telescopic OTA | High first-stage voltage gain |
| Push-pull second stage | Improved output voltage swing |
| Capacitive cross-coupled feedback | Effective transconductance enhancement and noise performance |
| PMOS pseudo-resistors | High resistance and DC rejection |

---

## 9. Design Specifications

| Parameter | Value |
| :--- | :--- |
| Technology | 180 nm CMOS |
| Supply voltage | 1.8 V |
| Bias current | 250 nA |
| Target mid-band gain | 60 dB |
| Architecture | Two-stage telescopic OTA |
| Feedback topology | Capacitive cross-coupled feedback |
| Design environment | Cadence Virtuoso |
| Application | Biomedical signal acquisition |

---

## 10. Architecture Summary

The proposed preamplifier integrates split-length transistor techniques, cross-coupled PMOS active loads, a push-pull output stage and capacitive feedback to achieve a balance between voltage gain, noise performance and power consumption.

The architecture is intended for low-power biomedical analog front ends used in ECG, EEG, neural recording, cochlear implants and portable healthcare monitoring systems.

---

[Back to Main Repository](../README.md)
