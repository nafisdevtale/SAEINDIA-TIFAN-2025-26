# SAEINDIA TIFAN 2025-26 — Automated Multi-Vegetable Transplanter

<p align="center">
  <strong>AGRICULTURAL AUTOMATION · EMBEDDED CONTROL · ELECTROMECHANICAL INTEGRATION</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Competition-SAEINDIA%20TIFAN%202026-153448?style=flat-square" alt="SAEINDIA TIFAN 2026" />
  <img src="https://img.shields.io/badge/Outcome-Qualified%20for%208th%20Edition%20Finals-16856D?style=flat-square" alt="Qualified for finals" />
  <img src="https://img.shields.io/badge/Focus-Electronics%20%26%20Embedded%20Systems-315B86?style=flat-square" alt="Electronics and embedded systems" />
</p>

An electrically powered **multi-vegetable seedling transplanter** developed for the SAEINDIA TIFAN competition. The machine uses an automated pick-and-place approach to support seedling transplantation through coordinated electromechanical subsystems.

**My role:** Electronics Team Lead, **Team Interceptor**  
**Institution:** Dr. D. Y. Patil College of Engineering, Akurdi, Pune  
**Competition outcome:** Qualified for the **8th Edition SAEINDIA TIFAN 2026 Finals**, concluded on 2–3 April 2026.

---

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

The repository includes project photographs and subsystem documentation.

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

This repository documents the **2025–26 Automated Multi-Vegetable Transplanter**. Team Interceptor's subsequent **2026–27 Four-Row Autonomous Multirow Weeder** is a separate competition project and is not documented here.

---

## 9. Repository structure

```text
SAEINDIA-TIFAN-PROJECT/
├── Arduino_Code/          # Embedded control software
├── Images/                # Machine and subsystem photographs
└── README.md              # Project overview and documentation
```

---

## 10. Scope and documentation note

This repository records the project scope, publicly documented subsystem choices and engineering work associated with the 2026 transplanter. It is not a complete manufacturing package or a substitute for controlled engineering drawings, safety reviews or machine operating procedures.

For future revisions, technical claims should be supported by documented tests and measured results. No unverified performance, throughput or field-efficiency figures are claimed here.

---

<p align="center">
  <strong>TEAM INTERCEPTOR · SAEINDIA TIFAN 2026</strong><br/>
  <sub>Engineering agricultural automation through embedded control and integrated electromechanical systems.</sub>
</p>
