# Team Interceptor — SAEINDIA TIFAN Engineering Portfolio

<p align="center">
  <strong>AGRICULTURAL AUTOMATION · EMBEDDED CONTROL · ELECTROMECHANICAL SYSTEMS · MACHINE INTELLIGENCE</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Current%20Project-TIFAN%202027-153448?style=flat-square" alt="SAEINDIA TIFAN 2027" />
  <img src="https://img.shields.io/badge/Previous%20Project-TIFAN%202026-16856D?style=flat-square" alt="SAEINDIA TIFAN 2026" />
  <img src="https://img.shields.io/badge/Focus-Electronics%20%26%20Embedded%20Systems-315B86?style=flat-square" alt="Electronics and embedded systems" />
</p>

This repository brings together Team Interceptor's SAEINDIA TIFAN engineering work across two competition seasons. The 2025–26 transplanter documentation and firmware are retained as a historical project; the 2026–27 autonomous weeder is documented separately so that the two machines, their hardware and their code are not mixed.

## Current project — SAEINDIA TIFAN 2027

**Four-Row Autonomous Multirow Weeder**

Team Interceptor's current project is a four-row autonomous multirow weeder. My responsibilities are **Electronics Lead**, with an additional **AI Insights (proxy lead)** role.

| Area | Current documented baseline |
|---|---|
| Embedded computing | Raspberry Pi 5 (4 GB) |
| Motion platform | NEMA 23 stepper motors |
| Stepper drivers | DM542 |
| Energy storage | 36 V, 30 Ah lithium-ion battery retained from the previous project |
| Power conversion | 300 W step-down converter |
| Vision | Camera target: 1080p at 60 fps, suitable field of view at approximately 70–80 cm; selection remains separate from the confirmed hardware list |
| AI workstream | AI insights work is part of the project; model and deployment details will be documented when verified |

The Phase I presentation milestone was **12 December 2026**. The component list above records the current design baseline, not a claim that every subsystem has completed integration or field validation.

**[Open the 2026–27 project technical overview](2026-27_Multirow_Weeder/README.md)** for the electronics baseline, system boundaries, and items awaiting verified implementation details.

## Previous project — SAEINDIA TIFAN 2025–26

**Automated Multi-Vegetable Transplanter**

- Role: Electronics Team Lead, Team Interceptor.
- Outcome: Qualified for the 8th Edition SAEINDIA TIFAN 2026 Finals.
- Historical firmware: [Arduino_Code](Arduino_Code/).
- Machine and subsystem photographs: [Images](Images/).

The following sections preserve the detailed documentation for this completed 2025–26 transplanter. Its Arduino Mega, NEMA 17, TB6600 and BTS7960 implementation must not be treated as the hardware baseline for the 2026–27 weeder.

---

## Archived project documentation — 2025–26 Automated Multi-Vegetable Transplanter

## 1. Project overview

Agricultural transplanting involves repetitive, carefully timed operations. This project explores how embedded control, motor actuation, sensing and an integrated electrical power system can be combined into an automated seedling-transplanting machine.

The engineering work brought together mechanical, electrical and control subsystems. My responsibility was to lead the **electronics subsystem** and contribute to its design, integration, testing and technical documentation.

### System objectives

- Automate the seedling pick-and-place operation.
- Coordinate multiple motor-driven axes.
- Integrate embedded control with actuator and sensor hardware.
- Establish a battery-powered electrical system with solar-assisted charging.
- Test and troubleshoot subsystem behaviour as part of the complete machine.

---

## 2. My role — Electronics Team Lead

I led the electronics work within a multidisciplinary engineering team.

### Key responsibilities

- Electrical-system design and subsystem integration.
- Arduino Mega programming and embedded control.
- Stepper-motor control and driver integration.
- Limit-switch sensor interfacing.
- Battery-system planning and solar-charging integration.
- Automation-sequence development.
- Hardware testing, troubleshooting and technical documentation.

The work required coordination between the control hardware, motion system, sensing inputs and electrical power subsystem.

---

## 3. System architecture

The machine can be understood through five connected engineering blocks:

| Subsystem | Documented implementation |
|---|---|
| **Controller** | Arduino Mega |
| **Motion** | 7 NEMA 17 stepper motors and 1 DC geared motor |
| **Motor drivers** | TB6600 stepper drivers and BTS7960 DC motor driver |
| **Sensing** | Limit-switch sensors |
| **Electrical power** | 36 V, 30 Ah lithium-ion battery |
| **Solar charging** | 335 W solar panel with MPPT charge controller |

### Functional view

```text
             Operator / Machine Inputs
                       |
                       v
              +----------------+
              |   Arduino Mega |
              | Embedded Logic |
              +----------------+
                 |          ^
        Control  |          |  Limit-switch
        signals  |          |  feedback
                 v          |
          +----------------------+
          | Motor Driver Stage   |
          | TB6600 / BTS7960     |
          +----------------------+
                 |
                 v
          +----------------------+
          | Motion & Actuation   |
          | Stepper / DC Motors  |
          +----------------------+

       Electrical Power Subsystem
       Battery + MPPT + Solar Input
```

This is a high-level functional representation, not a wiring schematic or a substitute for the detailed electrical documentation.

---

## 4. Engineering focus

### Multi-axis motion coordination

The system uses seven NEMA 17 stepper motors alongside a DC geared motor. Coordinating the actuator system was a key integration challenge for the automated pick-and-place mechanism.

### Embedded control and sensing

The Arduino Mega provides the embedded-control platform. Limit switches provide machine-position or mechanism-state inputs to the control system.

### Power integration

The electrical system combines a 36 V, 30 Ah lithium-ion battery with an MPPT charge controller and a 335 W solar panel for solar-assisted charging.

### Integration and validation

Electronics work involved integrating the controller, motor drivers, actuators, sensor inputs and power subsystem, followed by testing and troubleshooting at subsystem and machine level.

---

## 5. Technology and engineering domains

**Programming & control**
- Embedded C/C++
- Arduino programming
- Motion-control logic
- Automation-sequence development

**Hardware**
- Arduino Mega
- NEMA 17 stepper motors
- TB6600 stepper drivers
- BTS7960 DC motor driver
- Limit switches

**Power**
- Lithium-ion battery system
- MPPT charge controller
- Solar-assisted charging

**Engineering domains**
- Embedded systems
- Electronics integration
- Agricultural automation
- Robotics and actuation
- Sensor interfacing
- Power electronics

---

## 6. Engineering challenges

The project involved practical integration challenges, including:

1. Coordinating multiple stepper-motor axes for the machine's pick-and-place operation.
2. Interfacing motor drivers with the embedded controller and actuators.
3. Integrating limit-switch feedback into the control system.
4. Planning and integrating the battery and solar-assisted charging subsystem.
5. Testing, troubleshooting and documenting the electronics subsystem within a multidisciplinary machine.

---

## 7. Project gallery

The repository includes project photographs and subsystem documentation for the 2025–26 transplanter. These images do not depict the 2026–27 weeder.

### Complete machine
![Complete Machine](Images/Complete_Machine.jpeg)

### Electronics control system
![Electronics Control System](Images/Electronics_Control_Box.jpg)

### Arduino control system
![Arduino Control System](Images/Arduino_Control_System.jpeg)

### Motor-driver system
![TB6600 Driver System](Images/TB6600_Driver_System.jpeg)

### Custom PCB
![Custom PCB](Images/Custom_PCB.jpeg)

### Solar integration
![Solar Integration](Images/Solar_Panel_Integration.jpeg)

### Competition demonstration
![Competition Demonstration](Images/Competition_Demo.jpeg)

### Team Interceptor
![Team at TIFAN](Images/Team_At_Tifan.jpeg)

---

## 8. Competition outcome

**Team Interceptor qualified for the 8th Edition SAEINDIA TIFAN 2026 Finals.**

The finals were concluded on **2–3 April 2026** at Mahatma Phule Krishi Vidyapeeth (MPKV), Rahuri.

This archived section documents only the **2025–26 Automated Multi-Vegetable Transplanter**. Team Interceptor's subsequent **2026–27 Four-Row Autonomous Multirow Weeder** has its own [technical overview](2026-27_Multirow_Weeder/README.md).

---

## 9. Repository structure

```text
SAEINDIA-TIFAN-2025-26/
├── 2026-27_Multirow_Weeder/
│   └── README.md          # Current four-row autonomous weeder overview
├── Arduino_Code/          # Archived 2025–26 transplanter firmware
├── Images/                # 2025–26 transplanter photographs
└── README.md              # Team Interceptor TIFAN portfolio
```

---

## 10. Scope and documentation note

The archived sections in this README record the publicly documented subsystem choices and engineering work associated with the 2025–26 transplanter. The separate 2026–27 project page records only the newer machine's current documented design baseline. Neither set of notes is a complete manufacturing package or a substitute for controlled engineering drawings, safety reviews or machine operating procedures.

For future revisions, technical claims should be supported by documented tests and measured results. No unverified performance, throughput or field-efficiency figures are claimed here.

---

<p align="center">
  <strong>TEAM INTERCEPTOR · SAEINDIA TIFAN ENGINEERING PORTFOLIO</strong><br/>
  <sub>2025–26 Automated Transplanter · 2026–27 Four-Row Autonomous Multirow Weeder</sub>
</p>
