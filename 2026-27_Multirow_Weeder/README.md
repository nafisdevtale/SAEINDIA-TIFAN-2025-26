# SAEINDIA TIFAN 2026–27 — Four-Row Autonomous Multirow Weeder

<p align="center">
  <strong>AGRICULTURAL AUTOMATION · AUTONOMOUS SYSTEMS · EMBEDDED CONTROL · MACHINE INTELLIGENCE</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Competition-SAEINDIA%20TIFAN%202027-153448?style=flat-square" alt="SAEINDIA TIFAN 2027" />
  <img src="https://img.shields.io/badge/Project-Four--Row%20Autonomous%20Weeder-16856D?style=flat-square" alt="Four-row autonomous weeder" />
  <img src="https://img.shields.io/badge/Status-Development-315B86?style=flat-square" alt="Development" />
</p>

## Project overview

Team Interceptor is developing a **four-row autonomous multirow weeder** for SAEINDIA TIFAN 2027. The project combines embedded computing, motor-driven actuation, electrical power integration and an AI-insights workstream.

**My responsibilities**
- **Electronics Lead** — electronics architecture, component integration and electrical subsystem development.
- **AI Insights (proxy lead)** — supporting the project's AI-related workstream.

**Institution:** Dr. D. Y. Patil College of Engineering, Akurdi, Pune.  
**Phase I presentation milestone:** 12 December 2026.

This page records the current documented design baseline. It is not a final wiring diagram, released bill of materials, validated safety case or claim of completed field performance.

## 1. Current electronics baseline

| Subsystem | Current documented selection / direction | Documentation status |
|---|---|---|
| Embedded computer | Raspberry Pi 5, 4 GB RAM | Selected |
| Motion actuators | NEMA 23 stepper motors | Selected motor family; final quantity and ratings should be recorded with the released BOM |
| Stepper drivers | DM542 | Selected driver family |
| Energy storage | 36 V, 30 Ah lithium-ion battery retained from the 2025–26 transplanter | Retained baseline; condition and current capacity should be revalidated before use |
| DC power conversion | 300 W step-down converter | Converter rating recorded; exact input/output voltage, current limits and protection details remain to be documented |
| Vision input | Target of 1080p at 60 fps, suitable field of view at approximately 70–80 cm | Selection requirement only; no camera model is claimed as selected |
| AI insights | AI-related subsystem/workstream | Model, dataset, inference pipeline and deployment details are not asserted here |

### Important distinction from the previous season

The 2025–26 transplanter used an Arduino Mega, NEMA 17 motors and TB6600 stepper drivers. Those are historical project details. The current 2026–27 design baseline uses a Raspberry Pi 5 (4 GB), NEMA 23 motors and DM542 drivers. The previous season's Arduino sketch is not firmware for this weeder.

## 2. High-level system view

The following is a conceptual subsystem map, not a pin-level or power-wiring schematic.

```mermaid
flowchart TD
    V[Vision input<br/>1080p60 target; camera not yet specified]
    PI[Raspberry Pi 5<br/>4 GB]
    AI[AI insights workstream]
    CTRL[Motion-control interface<br/>implementation to be documented]
    DRV[DM542 stepper drivers]
    MOT[NEMA 23 stepper motors]
    BAT[36 V, 30 Ah lithium-ion battery]
    PWR[Power distribution and protection]
    DC[300 W step-down converter]

    V --> PI
    PI --> AI
    PI --> CTRL
    CTRL --> DRV
    DRV --> MOT
    BAT --> PWR
    PWR --> DRV
    PWR --> DC
    DC --> PI
```

The diagram indicates functional blocks only. The final control-interface topology, logic-level compatibility, grounding, protection, wiring, connector selection and converter output rails must be based on the verified electrical design before this is used for assembly.

## 3. Electronics engineering scope

The electronics workstream covers:
- Embedded-computing integration around the Raspberry Pi 5.
- NEMA 23 actuator and DM542 driver integration.
- Power architecture using the retained battery and 300 W step-down converter.
- Camera/vision hardware integration against the stated resolution, frame-rate, field-of-view and working-distance requirements.
- Sensor and control-interface integration as the final machine architecture is established.
- Electrical testing, fault isolation, system integration and documentation.

The AI Insights workstream is tracked separately from the electronics BOM. No model accuracy, detection rate, weed-recognition method or autonomous navigation capability is claimed in this overview.

## 4. Engineering details to complete

The following items should be added only after the design is confirmed and tested:

| Item | Information needed |
|---|---|
| NEMA 23 motors | Quantity, rated current, holding torque, winding data and mechanical load assumptions |
| DM542 drivers | Exact model/variant, supply range, current setting, microstep setting and signal-interface requirements |
| Battery | Cell chemistry, BMS limits, measured state of health, continuous/peak current and protection |
| 300 W converter | Manufacturer/model, input range, output voltage/current, efficiency, cooling and protection |
| Raspberry Pi interface | Real-time motion-control arrangement, signal conditioning, isolation and fail-safe behaviour |
| Sensors | Sensor types, quantity, mounting locations and interface details |
| Vision | Selected camera, lens/FOV, exposure behaviour, working distance and mounting arrangement |
| AI insights | Dataset provenance, model, inference hardware, update strategy and measured validation results |
| Validation | Bench tests, actuator tests, power tests, autonomy tests and field-trial evidence |

## 5. Repository separation

- The root [README](../README.md) is the season-by-season Team Interceptor portfolio.
- [Arduino_Code](../Arduino_Code/) contains the archived 2025–26 transplanter sketch and its notes.
- [Images](../Images/) contains photographs of the 2025–26 transplanter.
- This directory contains the 2026–27 weeder documentation.

New firmware, circuit diagrams, test logs and photographs should be added under this 2026–27 project directory only when they are ready to be attributed to the weeder.

## 6. Technical integrity and safety note

A component being selected does not establish that the full machine has been integrated or validated. Do not use the conceptual diagram as a wiring instruction. Confirm motor/driver compatibility, battery and converter limits, protection, emergency-stop behaviour, safe isolation and control failure modes through the engineering design and test process.

No throughput, weeding efficiency, crop-damage rate, detection accuracy or field-performance figures are published here because verified measurements have not been added to this repository.

---

<p align="center">
  <strong>TEAM INTERCEPTOR · SAEINDIA TIFAN 2027</strong><br/>
  <sub>Four-Row Autonomous Multirow Weeder · Electronics and AI Insights</sub>
</p>
