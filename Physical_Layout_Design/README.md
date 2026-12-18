
# Physical Layout Design

## Overview

The physical layout of the proposed two-stage telescopic Operational Transconductance Amplifier (OTA) was implemented using 180 nm CMOS technology in Cadence Virtuoso.

The layout represents the physical implementation of the transistor-level schematic, including MOSFET placement, interconnections, biasing circuitry and power supply routing.

The primary objective of the layout design is to preserve the electrical characteristics of the proposed architecture while minimising area, parasitic effects and device mismatch.

Physical layout design is particularly important in low-power and low-noise analog integrated circuits, where small variations in device characteristics can significantly influence overall performance.

---

## 1. Proposed OTA Layout

![Proposed OTA Layout](./OTA_LAYOUT.png)

*Fig. 1: Physical layout of the proposed two-stage telescopic OTA in 180 nm CMOS technology.*

The physical layout incorporates the major functional blocks of the proposed OTA architecture:

- NMOS differential input stage.
- Split-length transistor configuration.
- Cross-coupled PMOS active loads.
- Push-pull second amplification stage.
- Current mirror and biasing circuitry.
- Power supply and ground interconnections.

The physical implementation is intended to preserve the high-gain and low-power characteristics of the proposed schematic architecture.

---

## 2. Layout Specifications

| Parameter | Specification |
| :--- | :--- |
| Technology | 180 nm CMOS |
| Design Tool | Cadence Virtuoso |
| Circuit Architecture | Two-stage telescopic OTA |
| Supply Voltage | 1.8 V |
| Bias Current | 250 nA |
| OTA Core Layout Area | 0.065 mm² |
| Design Type | Analog Integrated Circuit |
| Application | Biomedical Analog Front End |

The reported OTA core area is:

$$
A_{layout}=0.065\ mm^2
$$

Expressed in square micrometres:

$$
A_{layout}=65000\ \mu m^2
$$

A compact layout is desirable for biomedical integrated circuits, particularly in portable and implantable devices where physical size is an important design constraint.

---

## 3. Analog Layout Design Considerations

### 3.1 Device Matching

Device matching is a critical requirement in differential analog circuits.

Mismatch between MOSFETs can introduce:

- Input offset voltage.
- Differential gain imbalance.
- Increased common-mode gain.
- Reduced CMRR.
- Variations in bias current.

Appropriate transistor placement and matching techniques help minimise the effects of process gradients and local manufacturing variations.

Common analog layout techniques include:

- Common-centroid placement.
- Interdigitated transistor placement.
- Identical transistor orientation.
- Dummy transistors.
- Uniform device surroundings.

These techniques are particularly relevant to differential input pairs, current mirrors and active load transistors.

### 3.2 Layout Symmetry

Symmetrical layout is important for maintaining balanced operation between the positive and negative signal paths of a differential amplifier.

Layout symmetry helps reduce:

- Unequal parasitic capacitances.
- Routing resistance mismatch.
- Differential signal imbalance.
- Common-mode to differential-mode conversion.

Maintaining symmetry is especially important for the differential input stage and cross-coupled PMOS active load configuration.

### 3.3 Transistor Placement

The placement of transistors influences circuit area, routing complexity and parasitic effects.

Related transistors should be placed close to each other wherever practical to minimise interconnection lengths and improve matching.

Important placement considerations include:

- Proximity of matched transistor pairs.
- Compact arrangement of amplification stages.
- Minimisation of unnecessary routing.
- Appropriate separation of sensitive signal nodes.
- Consistent device orientation.

### 3.4 Power Supply and Ground Routing

Power supply and ground interconnections are essential for maintaining reliable circuit operation.

Poor supply routing can introduce voltage drops, unwanted coupling and additional noise.

Important considerations include:

- Appropriate metal widths.
- Low-resistance supply paths.
- Reliable substrate and well connections.
- Minimisation of unwanted coupling to sensitive analog nodes.

### 3.5 Noise Isolation

Biomedical amplifiers process extremely weak input signals and are therefore sensitive to substrate noise and electrical interference.

Noise isolation techniques commonly used in analog layouts include:

- Guard rings.
- Substrate contacts.
- Well contacts.
- Separation of sensitive signal paths.
- Appropriate grounding and shielding.

These techniques help reduce unwanted noise coupling and improve analog circuit reliability.

---

## 4. Parasitic Effects in Physical Layout

Unlike schematic-level simulations, physical layouts introduce additional resistance and capacitance due to interconnections, transistor geometries and surrounding structures.

The major parasitic components include:

| Parasitic Component | Potential Effect |
| :--- | :--- |
| Metal interconnect resistance | Voltage drop and signal degradation |
| Interconnect capacitance | Reduced bandwidth and increased delay |
| Junction capacitance | Changes in frequency response |
| Coupling capacitance | Unwanted signal coupling |
| Contact and via resistance | Additional resistance in signal and supply paths |

Parasitic capacitances at high-impedance nodes are particularly important in telescopic OTA architectures because they can influence the dominant pole and frequency response.

For a simplified RC node, the pole frequency is expressed as:

$$
f_p=\frac{1}{2\pi RC}
$$

An increase in parasitic capacitance can reduce the pole frequency and affect the overall amplifier bandwidth.

Therefore, post-layout simulation is essential to evaluate circuit performance after physical implementation.

---

## 5. Physical Verification Methodology

Physical verification is an important stage in the analog integrated circuit design flow.

### 5.1 Design Rule Check (DRC)

DRC verifies whether the physical layout satisfies the geometrical manufacturing rules specified by the process technology.

Typical checks include:

- Minimum metal width.
- Minimum spacing between layers.
- Contact and via dimensions.
- Layer enclosure requirements.
- Transistor geometry restrictions.

### 5.2 Layout Versus Schematic (LVS)

LVS compares the electrical connectivity extracted from the physical layout with the original transistor-level schematic.

The verification evaluates:

- Transistor connectivity.
- Device dimensions.
- Number of devices.
- Electrical connections.
- Input and output terminals.

### 5.3 Parasitic Extraction (PEX)

Parasitic extraction identifies additional resistance and capacitance introduced by the physical layout.

The extracted parasitic elements are incorporated into the circuit representation for post-layout simulation.

This enables a more realistic evaluation of amplifier performance.

The research paper reports post-layout simulation results. Separate DRC and LVS verification reports are not included in the available documentation.

---

## 6. Post-Layout Performance Evaluation

Post-layout simulations were performed to evaluate the performance of the proposed preamplifier after physical implementation of the OTA.

The post-layout results were compared with the corresponding pre-layout simulation results to investigate the influence of layout parasitics.

### Key Performance Parameters

| Parameter | Reported Value |
| :--- | :--- |
| Mid-Band Gain | 60.73 dB |
| Bandwidth | 3.66 kHz |
| Static Power Consumption | 0.99 µW |
| Common Mode Rejection Ratio | 75 dB |
| Noise Density at 10 Hz | 52.89 pV²/Hz |
| OTA Core Layout Area | 0.065 mm² |

### Observations

- The pre-layout and post-layout gain responses closely follow each other.
- The input-referred noise responses exhibit closely matching characteristics.
- The proposed preamplifier maintains high mid-band voltage gain after physical implementation.
- The design achieves ultra-low static power consumption.
- The physical implementation introduces limited degradation in the plotted gain and noise responses.

Detailed gain, noise and power simulation results are available in the Simulation section of this repository.

---

## 7. Physical Design Workflow

The physical implementation and verification workflow for an analog integrated circuit can be represented as follows:

```mermaid
flowchart TD
    A[Transistor-Level Schematic] --> B[Pre-Layout Simulation]
    B --> C[Transistor Placement]
    C --> D[Physical Layout and Routing]
    D --> E[Design Rule Check]
    E --> F[Layout Versus Schematic]
    F --> G[Parasitic Extraction]
    G --> H[Post-Layout Simulation]
    H --> I[Performance Evaluation]
```

This workflow illustrates the standard stages involved in physical implementation and verification of analog integrated circuits.

---

## 8. Key Layout Design Objectives

- Compact physical implementation.
- Improved device matching.
- Balanced differential signal paths.
- Reduced interconnect parasitics.
- Reliable power supply and ground connections.
- Preservation of schematic-level performance.
- Low-power and low-noise operation.
- Suitability for biomedical integrated circuit applications.

---

## 9. Conclusion

The physical layout of the proposed two-stage telescopic OTA was implemented in 180 nm CMOS technology using Cadence Virtuoso, achieving a reported core area of 0.065 mm².

The close agreement between pre-layout and post-layout simulation results demonstrates that the physical implementation preserves the principal gain and noise characteristics of the proposed architecture.

The combination of compact physical implementation, high voltage gain, low noise and ultra-low power consumption makes the proposed preamplifier a promising candidate for biomedical analog front-end applications.

All reported performance results are obtained through simulations. Fabricated silicon measurements are not included in this project documentation.

---

[Back to Main Repository](../README.md)

