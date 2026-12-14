![ProstheSense • From Sensing to Sensation](media/banner.svg)

**[▶ Watch on YouTube](https://youtu.be/8EaPen8A1zE)**　 · 　[View the circuit](hardware/circuit.webp)　 · 　[Android debug APK](android/ProstheSenseV7p5.apk)　 · 　[Research roadmap](media/roadmap.webp)

## What changes inside a prosthetic socket?

A sensor trace can show **when** a signal changes. A socket view can show **where** that sensor sits. ProstheSense brings both views into one Android session so researchers can compare contact signals across four locations and save the traces for analysis.

The first prototype connects three areas of development — sensor electronics, wireless acquisition and mobile visualization. The longer-term research question is whether repeatable measurements can eventually guide socket adjustments and sensory feedback.

## Four sensors, three perspectives

| Live readings | Around the rim | Rotating socket |
|:---:|:---:|:---:|
| ![Live gauges and sensor positions](media/63.png) | ![Circular view with four sensor markers](media/135.png) | ![Rotated transparent socket](media/171.png) |
| 01:03 · Compare channels | 02:15 · Locate a change | 02:51 · Inspect another angle |

[**Open the full demonstration**](https://youtu.be/8EaPen8A1zE) to follow Bluetooth Low Energy (BLE) setup, session configuration, unwrapped and hybrid views, trend charts and CSV recording. [Download the MP4](media/demo.mp4?raw=true)

> **Reading the colors** — Only the four marked positions have sensors. Colors between markers are interpolated. The gauges show relative analog-to-digital converter (ADC) readings. Pressure in kPa, socket fit and clinical outcomes cannot be inferred from these displays.

## Inside the prototype

Four force-sensitive resistors (FSRs) feed channels C0–C3 of a 16-channel analog multiplexer. Each sensing node has a resistor and capacitor to ground. The Seeed Studio XIAO nRF52840 selects a channel and reads the shared analog output. The remaining inputs offer room to investigate denser sensor placement.

[![Initial wiring with four FSRs, RC networks, multiplexer and XIAO nRF52840](hardware/circuit.webp)](hardware/circuit.webp)

*Initial wiring reference. Component values, pin assignments and acquisition timing still need bench verification. The 16 inputs describe multiplexer capacity. The demo covers four channels.*

## From prototype to evidence

| Status | Engineering milestone |
|---|---|
| 🟢 Demonstrated | Android session setup, four gauges, spatial views and CSV recording |
| 🔵 Initial implementation | Four-channel sensing circuit and multiplexed acquisition |
| 🟠 Next experiment | Load one sensor at a time and verify the corresponding gauge, socket marker and exported CSV column |
| 🟣 Planned | Calibrate under repeated loads, evaluate mounting repeatability and add synchronized motion sensing |

[Read the proposed bench protocol](docs/validation.md) · [Download Android 7.5.0](android/ProstheSenseV7p5.apk) · [Check build details](android/README.md)

**Research use only.** The APK is a debuggable development build. Clinical performance and end-to-end measurement accuracy remain unverified.

## From sensing to sensation

![Five research stages from monitoring to neural interfaces](media/roadmap.webp)

**V01** is the current monitoring research stage. The app version is tracked separately. **V02** explores adaptive fit and control. **V03** asks whether wearable cues can communicate contact events. **V04** and **V05** are long-term research directions for location-specific feedback and neural interfaces. The illustration depicts aspirations beyond the current prototype.

## Work with us

| Partner | First collaboration | Tangible outcome |
|---|---|---|
| 🔬 Research groups | Compare repeated loading cycles across sensor locations | A shared protocol and dataset for quantifying drift and hysteresis |
| 🏭 Industry partners | Co-design a removable sensor carrier and compact acquisition board | A socket-mounted prototype for assembly and durability testing |
| 💡 Investors and translational partners | Support a feasibility study with a prosthetics lab | A decision on pilot readiness based on repeatability, assembly cost and operator feedback |

Created by **Dr. Ahmed Reda Mohamed**  
Interdisciplinary Research Center for Communication Systems and Sensing, KFUPM

To start a collaboration, open a GitHub issue with your proposed experiment, available facilities and desired outcome. Keep participant information and confidential designs out of public issues.
