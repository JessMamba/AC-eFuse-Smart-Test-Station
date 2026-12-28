# AC eFuse – Smart Test Station

### Intelligent AC Electronic Protection and Power Analysis System

![Power Electronics](https://img.shields.io/badge/Power-Electronics-blue)
![MCU](https://img.shields.io/badge/MCU-STM32G431-green)
![Voltage](https://img.shields.io/badge/Design%20Voltage-230VAC-red)
![Power](https://img.shields.io/badge/Target%20Power-500W-orange)
![EDA](https://img.shields.io/badge/EDA-Altium%20Designer-purple)
![Simulation](https://img.shields.io/badge/Simulation-PSpice-blue)
![Status](https://img.shields.io/badge/Status-Hardware%20Design%20Completed-brightgreen)

![AC eFuse PCB](Images/PCB_3D_Top.png)

## 1. Project Overview

The AC eFuse – Smart Test Station is a power electronics and embedded systems engineering project developed during my Research and Development (R&D) internship at Burel Elektronik Ltd. Şti., Bursa, Türkiye.

The objective of this project is to develop an intelligent electronic protection and power analysis platform for the controlled first-time energization and testing of electrical and electronic devices operating at 220–230 VAC.

Unlike conventional mechanical fuses, the proposed architecture combines semiconductor-based AC switching, independent hardware fault detection, controlled precharge, galvanically isolated measurements, and microcontroller-based system supervision.

The system is designed to support the evaluation of different types of devices under test (DUTs), including:

- Switch-mode power supplies (SMPS)
- Industrial electronic boards
- Capacitive loads
- Transformers
- Electric motors
- Resistive loads

The project integrates power electronics, analog electronics, digital logic, embedded systems, circuit simulation, and PCB engineering into a unified architecture.

## 2. Engineering Objectives

- Develop a bidirectional solid-state AC switching system.
- Implement hardware-based overcurrent and short-circuit protection.
- Minimize dependence on microcontroller software for critical protection functions.
- Develop controlled first-time energization using a precharge architecture.
- Implement galvanically isolated voltage and current measurements.
- Monitor system operating conditions and detect abnormal behavior.
- Develop a power analysis architecture based on the STM32 microcontroller.
- Design a professional PCB considering electrical isolation, thermal management, and signal integrity.
- Provide a reusable laboratory platform for electronic device testing.

## 3. Target Technical Specifications

| Parameter | Design Specification |
|---|---|
| Input voltage | 220–230 VAC |
| Grid frequency | 50 Hz |
| Target DUT power | Up to 500 W |
| Current-path design target | 5 A |
| Switching topology | Back-to-back N-channel MOSFETs |
| Main controller | STM32G431CBT6 |
| Protection architecture | Independent hardware fault detection |
| Current sensing | ACS725 Hall-effect sensor |
| Voltage sensing | AMC3330 isolated amplifiers |
| Gate driver | UCC21710 |
| Precharge | Current-limiting element with relay bypass |
| Control voltage | 3.3 V |
| Auxiliary supply | 5 V DC |
| Isolated gate supply | 15 V DC |
| Simulation software | Cadence PSpice |
| PCB design software | Altium Designer |

All electrical ratings are design targets. Final operating limits remain subject to component-level analysis, prototype testing, and safety validation.

## 4. System Architecture

```mermaid
flowchart TD
    A[AC Mains Input] --> B[Input Protection and EMI Filter]
    B --> C[Current Sensing]
    C --> D[Back-to-Back MOSFETs]
    D --> E[Precharge and Bypass Circuit]
    E --> F[Device Under Test]

    B --> G[Isolated AC/DC Supply]
    G --> H[3.3V Control Supply]
    G --> I[Isolated Gate Supply]

    C --> J[Hardware Overcurrent Detection]
    B --> K[Line Voltage Sensing]
    F --> L[DUT Voltage Sensing]

    J --> M[Hardware Fault Latch]
    M --> N[Safety Interlock]
    N --> O[Isolated Gate Driver]
    I --> O
    O --> D

    C --> P[STM32G431]
    K --> P
    L --> P
    H --> P

    P --> Q[Precharge and Run Control]
    Q --> N
    Q --> E

    P --> R[External Watchdog]
    R --> N

    S[Power Supervisor] --> N
    T[Start and Stop Controls] --> N
    P --> U[Power Analysis]
```

The architecture separates the high-voltage power path, analog measurement circuits, hardware protection logic, and low-voltage embedded control system.

Critical protection functions are designed to operate independently of the STM32 firmware.

## 5. Power Electronics Design

### 5.1 Bidirectional AC Switching

The main power switching stage uses two N-channel power MOSFETs connected in a back-to-back common-source configuration.

A single MOSFET cannot fully block bidirectional AC current because of its intrinsic body diode. The back-to-back configuration enables controlled conduction and blocking in both AC polarities.

The selected power MOSFET candidate is the IPW90R120C3.

The switching architecture was developed to investigate:

- Bidirectional AC conduction.
- Semiconductor-based power interruption.
- Gate-source voltage control.
- Switching losses and conduction losses.
- Transient voltage protection.
- Safe operating area requirements.

Final MOSFET selection and fault interruption capability require experimental verification.

### 5.2 Isolated Gate Driver

The UCC21710 isolated gate driver is used in the gate control architecture.

The gate-driving circuit incorporates:

- Galvanic isolation between control and power domains.
- Isolated gate-driver power supply.
- Separate turn-on and turn-off gate resistors.
- Gate-source protection components.
- Driver-ready and fault feedback signals.
- Hardware-controlled driver inhibition.

A dedicated isolated DC/DC converter provides the floating gate-driver supply.

## 6. Hardware-Based Protection System

One of the main engineering objectives of this project is to implement a protection system that does not rely exclusively on microcontroller software.

### 6.1 Overcurrent Detection

The ACS725 Hall-effect current sensor provides an analog signal proportional to the current flowing through the DUT.

A TLV3202 dual comparator is used to implement positive and negative current threshold detection.

The window comparator architecture enables overcurrent detection during both positive and negative AC half-cycles.

### 6.2 Hardware Fault Latch

The protection architecture incorporates SR latch and flip-flop logic to retain detected fault conditions.

The fault latch is intended to prevent automatic re-energization after an abnormal operating condition.

The hardware protection chain includes:

- Overcurrent detection.
- Fault signal conditioning.
- Hardware fault latching.
- Safety interlock logic.
- Gate-driver inhibition.
- Precharge timeout handling.
- Controlled restart conditions.

The protection response is designed to remain independent of normal firmware execution.

### 6.3 External Watchdog and Power Supervisor

The TPS3431 external watchdog monitors microcontroller activity through a heartbeat signal.

The TPS3809 voltage supervisor monitors the low-voltage control supply and supports safe startup behavior.

These devices are incorporated to address abnormal conditions such as:

- Microcontroller software failure.
- Firmware execution freeze.
- Missing heartbeat signals.
- Unstable control supply voltage.
- Unexpected power-on behavior.

## 7. Controlled Precharge and RUN Architecture

Electrical devices containing capacitors, transformers, or motor loads may draw significant inrush current during initial energization.

To address this behavior, the proposed system incorporates a PRECHARGE and RUN architecture.

During PRECHARGE, a series current-limiting element restricts the initial current delivered to the DUT.

Once the required operating conditions are satisfied, a bypass relay is intended to establish the normal operating power path.

The final current-limiting component, precharge duration, and bypass criteria remain subject to load-dependent validation.

### Operating States

| State | Description |
|---|---|
| INITIALIZATION | System startup and safety checks |
| STOP | DUT power path disabled |
| PRECHARGE | Controlled initial energization |
| RUN | Normal operating condition |
| FAULT | Power path disabled following a detected fault |

```mermaid
stateDiagram-v2
    [*] --> INITIALIZATION
    INITIALIZATION --> STOP: Safety checks passed
    INITIALIZATION --> FAULT: Safety check failed
    STOP --> PRECHARGE: Valid START request
    PRECHARGE --> RUN: Precharge conditions satisfied
    PRECHARGE --> FAULT: Fault or timeout
    PRECHARGE --> STOP: STOP request
    RUN --> STOP: STOP request
    RUN --> FAULT: Fault detected
    FAULT --> INITIALIZATION: Authorized reset
```

The state machine represents the intended firmware behavior and hardware coordination strategy.

## 8. Analog Measurement System

### 8.1 Current Measurement

The ACS725 Hall-effect sensor is used to obtain current information for:

- Hardware overcurrent detection.
- RMS current calculation.
- Peak current monitoring.
- Power analysis.
- Load behavior evaluation.

### 8.2 Isolated Voltage Measurement

Two AMC3330 isolated amplifiers are incorporated into the measurement architecture.

These circuits are intended to measure:

- AC line input voltage.
- AC voltage delivered to the DUT.

The voltage measurement stages include high-voltage resistive dividers, isolated amplification, analog signal conditioning, and ADC-compatible output circuits.

### 8.3 Temperature Monitoring

An NTC-based temperature measurement circuit is incorporated into the design to support thermal monitoring.

The temperature measurement and thermal protection thresholds will be calibrated during prototype development.

## 9. STM32 Embedded Control Architecture

The STM32G431CBT6 microcontroller is selected as the central embedded control unit.

The planned firmware architecture includes:

- ADC-based analog measurements.
- Timer-triggered data acquisition.
- DMA-based ADC sampling.
- PRECHARGE and RUN state management.
- Hardware fault monitoring.
- External watchdog heartbeat generation.
- START and STOP command processing.
- System status indication.
- Electrical power calculations.

The proposed firmware uses Embedded C, STM32CubeMX, STM32CubeIDE, and STM32 HAL libraries.

Firmware development and hardware integration are the next stages of the project.

## 10. Electrical Power Analysis

The measurement architecture is designed to support the calculation of:

- RMS line voltage.
- RMS DUT voltage.
- RMS current.
- Peak current.
- Active power.
- Apparent power.
- Power factor.
- Electrical energy consumption.
- Operating temperature.

The planned digital measurement approach uses sampled voltage and current waveforms.

### RMS Voltage

$$
V_{RMS}=\sqrt{\frac{1}{N}\sum_{k=1}^{N}v_k^2}
$$

### RMS Current

$$
I_{RMS}=\sqrt{\frac{1}{N}\sum_{k=1}^{N}i_k^2}
$$

### Active Power

$$
P=\frac{1}{N}\sum_{k=1}^{N}v_ki_k
$$

### Apparent Power

$$
S=V_{RMS}I_{RMS}
$$

### Power Factor

$$
PF=\frac{P}{S}
$$

Measurement accuracy will depend on sensor calibration, ADC configuration, sampling synchronization, analog filtering, and phase compensation.

## 11. Circuit Simulation and Validation

Cadence PSpice was used during the development of the switching and hardware protection architecture.

The initial simulations were performed using reduced AC voltage levels to investigate circuit behavior before transitioning toward a mains-voltage hardware design.

The simulation work included:

- Back-to-back MOSFET switching.
- Overcurrent threshold detection.
- Comparator behavior.
- SR latch and fault memory operation.
- START and STOP logic.
- Power-on-reset behavior.
- Fault conditions during operation.
- Precharge timeout logic.
- Prevention of unintended restart.

### Hardware Fault Simulation

![Hardware Fault Simulation](Images/Fault_Simulation.png)

### Precharge and Safety Logic Simulation

![Precharge Simulation](Images/Precharge_Simulation.png)

The simulation results supported the development of the protection logic and control architecture. They do not establish the final short-circuit interruption capability or safety compliance of the physical system.

## 12. PCB Design and Development

The complete electronic schematic and PCB layout were developed using Altium Designer.

### Schematic Design

The project was organized into functional schematic blocks covering:

- AC input and protection.
- Auxiliary power supplies.
- Current sensing.
- Isolated voltage sensing.
- Hardware fault detection.
- Safety interlock logic.
- STM32 control.
- Isolated gate driving.
- Precharge and relay bypass.
- User interface.

### PCB Engineering Considerations

The PCB development process addressed:

- High-voltage and low-voltage domain separation.
- Electrical clearance and creepage considerations.
- Power-path trace sizing.
- Component placement and thermal considerations.
- Analog and digital signal separation.
- Ground polygon implementation.
- Gate-driver routing.
- Power distribution.
- Component library and footprint management.
- Silkscreen organization and functional labeling.

### PCB Routing

![PCB Routing](Images/PCB_Routing.png)

### 3D PCB Visualization

![PCB Top View](Images/PCB_3D_Top.png)

![PCB Bottom View](Images/PCB_3D_Bottom.png)

The schematic design, component selection, PCB routing, and hardware library preparation stages have been completed.

Final design-for-manufacturing and electrical safety reviews are required before prototype production and mains-voltage testing.

## 13. Main Electronic Components

| Component | Function |
|---|---|
| STM32G431CBT6 | Embedded control and measurement processing |
| IPW90R120C3 | Bidirectional AC power switching |
| UCC21710 | Isolated MOSFET gate driving |
| ACS725 | Hall-effect current sensing |
| AMC3330 | Isolated voltage measurement |
| TLV3202 | Hardware overcurrent detection |
| TLV9062 | Analog signal conditioning |
| TLV9061 | Analog reference buffering |
| TPS3431 | External watchdog |
| TPS3809 | Supply voltage supervision |
| SN74HC74 | Flip-flop-based safety logic |
| IRM-10-5 | Isolated auxiliary AC/DC supply |
| REM2A-0515S | Isolated gate-driver power supply |
| TPS7A4533 | 3.3 V voltage regulation |

## 14. Engineering Challenges

| Engineering Challenge | Design Approach |
|---|---|
| Bidirectional AC switching | Back-to-back MOSFET topology |
| Inrush current management | Controlled precharge and bypass architecture |
| Firmware-independent protection | Analog comparators and hardware fault latch |
| Microcontroller failure | External watchdog and hardware interlock |
| Unsafe startup behavior | Power supervisor and startup inhibition |
| High-voltage measurement | Isolated voltage sensing |
| Current measurement | Hall-effect current sensor |
| Gate-driver isolation | Dedicated isolated driver and floating supply |
| Mixed-signal PCB design | Functional partitioning and power distribution |
| Component management | Centralized schematic and PCB libraries |

## 15. Development Tools and Technologies

### Electronic Design and Simulation

- Altium Designer
- Cadence PSpice
- Schematic capture
- PCB layout and routing
- Electronic component selection
- Schematic and footprint library development

### Power Electronics

- Power MOSFETs
- Solid-state AC switching
- Isolated gate drivers
- Inrush current management
- Overcurrent protection
- Analog measurement circuits

### Embedded Systems

- STM32G431
- ARM Cortex-M4
- Embedded C
- STM32CubeMX
- STM32CubeIDE
- ADC, DMA, GPIO, and timers
- Hardware watchdog
- Finite state machine

### Mechanical Design

- SolidWorks enclosure development — planned

## 16. Project Development Status

- [x] System architecture development
- [x] Power electronics topology design
- [x] Hardware fault protection design
- [x] PSpice circuit simulations
- [x] Analog measurement architecture
- [x] STM32 hardware integration
- [x] Electronic component selection
- [x] Schematic design
- [x] PCB placement and routing
- [x] Schematic and PCB library preparation
- [ ] Final component and safety review

## 17. Future Improvements

- Complete STM32 firmware implementation.
- Develop calibrated RMS and electrical power measurements.
- Validate protection response times experimentally.
- Optimize the precharge strategy for different load types.
- Perform MOSFET safe operating area and thermal validation.
- Develop a protective mechanical enclosure using SolidWorks.
- Investigate adjustable software-based overload thresholds.
- Improve system diagnostics and fault reporting.
- Evaluate electromagnetic compatibility and electrical safety requirements.

## 18. Safety Notice

This project is an engineering prototype design involving potentially lethal AC mains voltages.

It is not a certified protection device and must not be considered a replacement for approved circuit breakers, fuses, or other mandatory electrical safety equipment.

The hardware has not yet undergone complete physical validation, short-circuit testing, insulation verification, or regulatory compliance assessment.

## 19. Acknowledgements

This project was developed during my R&D engineering internship at Burel Elektronik Ltd. Şti., Bursa, Türkiye.

I would like to express my sincere gratitude to Halil, Orçin, Mustafa, and Emirhan for their technical guidance, engineering experience, and continuous support throughout my internship.

This experience significantly strengthened my practical engineering skills and understanding of industrial electronic product development.

## 20. Author

**Jess Razafimanovolily**

Electrical and Electronics Engineering  
Bursa Technical University

Areas of interest:

Power Electronics | Embedded Systems | Hardware Design | PCB Engineering | Industrial Electronics | Research & Development

GitHub: https://github.com/JessMamba
