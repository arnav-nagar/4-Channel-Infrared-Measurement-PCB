
# 4-Channel Infrared Measurement Analog PCB

<img width="1280" height="720" alt="1785768373917" src="https://github.com/user-attachments/assets/e09dca81-9ba2-4b71-a751-c343feea3c94" />
<img width="1116" height="595" alt="1785768343821" src="https://github.com/user-attachments/assets/dcbb8ea0-2f71-4fda-bf82-d87603e0d117" />


---

## Project Overview

A four-channel analog PCB for an infrared-based paper measurement system, designed during an industrial electronics internship at **Jasch Gauging Technologies**.

The instrument uses a halogen lamp and optical filters to take measurements across different infrared wavelength bands. Since water and cellulose absorb infrared radiation differently depending on wavelength, measuring multiple bands allows the system to determine paper moisture and cellulose fibre weight separately, from the same spot on the sheet.

The project involved adapting the existing two-channel design to a four-channel architecture.

## How It Works

### 1. Optics

A single halogen lamp illuminates the paper. Light returning from the sheet passes through optical filters, while a common detector picks up the different wavelength bands. All four channels measure the same spot on the sheet.

### 2. Power Supply

The board receives an incoming supply, which is isolated and converted through a **Cosel SUCW1R51215C DC-DC converter** to ±15 V. Linear regulators, an **L7809** and a **KA7909**, then regulate the supply to ±9 V.

This two-stage approach serves two purposes:

- **Isolation:** The DC-DC converter breaks ground loops between the instrument and the machine on which it is mounted, helping prevent noise from affecting microvolt-level measurements.
- **Noise reduction:** Switching converters introduce electrical noise. The linear regulators following the converter provide cleaner supply rails for the analog circuitry.

### 3. Analog Signal Processing

Each channel has its own amplifier chain, using two operational amplifier types for different requirements:

- **OP07:** Used where precision and low input offset voltage are important.
- **AD797:** Used where low input voltage noise is critical.

This arrangement allows the circuit to address the precision and noise requirements of the measurement system.

<img width="1025" height="497" alt="1785768341342" src="https://github.com/user-attachments/assets/503860f7-2903-4f81-8cf8-be93923e4f7d" />
<img width="975" height="469" alt="1785768336698" src="https://github.com/user-attachments/assets/952b0995-30ac-4d9e-8a76-3208a96a250f" />


## Technical Work

- Studied and recreated the existing two-channel analog schematic using KiCad.
- Extended the design from two channels to four, with all channels sharing an isolated power supply.
- Selected components and appropriate SMD and through-hole footprints.
- Designed and routed the two-layer PCB.
- Implemented power distribution and grounding, with attention to channel return paths and potential coupling between high-gain amplifier stages.
- Integrated connectors and test points for measurement and debugging.
- Performed Design Rule Checks (DRC) and prepared the fabrication package.
- Completed PCB fabrication.

## Tools & Technologies

- KiCad
- Analog Circuit Analysis
- PCB Design and Layout
- Two-Layer PCB Routing
- Operational Amplifiers (OP07, AD797)
- Power Supply Design
- Design Rule Check (DRC)

## Project Status

**PCB fabrication completed.** Hardware inspection and validation are pending.

## My Contribution

Worked on schematic recreation, extending the design from two to four channels, component and footprint selection, PCB placement and routing, grounding, and fabrication preparation as part of the industrial internship.

## Repository Contents

| File | Description |
|---|---|
| `Jasch_S1.kicad_sch` | Four-channel circuit schematic |
| `Jasch_S1.kicad_pcb` | Two-layer PCB layout |
| `Jasch_S1.kicad_pro` | KiCad project file |
| `Jasch_S1pdf.pdf` | Schematic in PDF format |
| `Jasch_lib.kicad_sym` | Custom symbol library used by the schematic |

Open `Jasch_S1.kicad_pro` in KiCad to explore the project.

## Acknowledgement

This project was completed as part of an industrial electronics internship at **Jasch Gauging Technologies** and is published with permission from the company.
