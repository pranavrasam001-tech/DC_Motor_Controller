<img width="940" height="788" alt="image" src="https://github.com/user-attachments/assets/9043dde0-94b7-4610-af8c-e735c8efbf16" /># DC Motor Controller 

## About the Project

This is a 24V bidirectional brushed DC motor controller PCB designed in KiCad 10. The project is made to run a brushed DC motor forward and in reverse with speed control, for things like small robots, conveyors, and workshop machines. It is designed for motor currents up to 15A.

The board combines an STM32G431 microcontroller, HIP4082 full-bridge driver, four power MOSFETs, current sensing, encoder input, a 12V / 5V / 3.3V power supply, and protection circuits in one 2-layer PCB design.

> The design passes the KiCad electrical and design rule checks.

---

## Features

- Forward and reverse motor control with a full H-bridge
- 24V input with 15A fuse, reverse polarity protection, and surge protection
- STM32G431CBT6 microcontroller
- HIP4082 full-bridge MOSFET driver
- On-board 12V, 5V, and 3.3V power supply
- Motor current sensing with INA240
- Hardware shutdown for over-current, over-temperature, and low or high supply voltage
- Emergency stop and external control connector
- Speed knob, FWD/REV switch, and RUN switch
- Encoder, UART, I2C display, and SWD programming connectors
- Status LEDs and buzzer
- PCB manufacturing files included

---

## Tools and Components Used

- KiCad 10
- STM32G431CBT6 microcontroller
- HIP4082 full-bridge driver
- BSC040N08NS5 power MOSFETs
- INA240 current sense amplifier
- LM5164 12V regulator
- TPS62133 5V regulator
- AP7361C 3.3V regulator
- LM393 and LM339 comparators
- 74HC14, 74LVC14, and 74LVC1G11 logic chips
- Crystal oscillator
- Resistors
- Capacitors
- Inductors
- Connectors, switches, and test points

---

## What I Did

- Researched the motor driver circuit and component connections.
- Created the schematic in KiCad on a single sheet.
- Added the power input, regulators, STM32, gate driver, H-bridge, current sensing, encoder, and protection circuits.
- Connected the power, ground, PWM, control, sensing, and communication signals.
- Assigned footprints for all PCB-mounted components.
- Converted the schematic into a PCB layout.
- Placed the components in groups, with the high-current parts kept away from the signal parts.
- Routed the PCB tracks with thick copper for the motor power paths.
- Added ground copper on both sides of the board.
- Ran the electrical and design rule checks and fixed the errors.
- Generated Gerber, drill, and BOM files.

---

## Images

<img width="940" height="788" alt="image" src="https://github.com/user-attachments/assets/cf680538-ee84-414d-ab6c-86e964dc04bd" />
<img width="1030" height="730" alt="image" src="https://github.com/user-attachments/assets/84fb6c3d-da45-4ea3-a7ce-7c95ecde4566" />


---

## Bill of Materials (BOM)

Prices are from JLCPCB on 21 December 2026, for the parts of one board. The PCB, assembly, and shipping are not included.

| Name | Designator | Quantity | Unit Price (USD) | Total Cost (USD) |
|---|---|---:|---:|---:|
| PS1240P02BT | BZ1 | 1 | $0.1994 | $0.1994 |
| 470uF 50V | C1, C2, C54-C56 | 5 | $0.8973 | $4.4865 |
| 2.2uF 50V X7R | C3 | 1 | $0.2647 | $0.2647 |
| 2.2uF 100V X7R | C5, C6 | 2 | $0.2402 | $0.4804 |
| 2.2nF 50V X7R | C7 | 1 | $0.0064 | $0.0064 |
| 22uF 25V X7R | C8, C9 | 2 | $1.2604 | $2.5208 |
| 3.3nF 50V X7R | C10, C14 | 2 | $0.0062 | $0.0124 |
| 56pF 50V C0G | C11 | 1 | $0.0040 | $0.0040 |
| 10uF 25V X7R | C12 | 1 | $0.2122 | $0.2122 |
| 100nF 50V X7R | C4, C13, C19, C21-C24, C26, C28, C29, C32, C34-C44, C47, C50-C53, C64, C68-C70 | 31 | $0.0044 | $0.1364 |
| 22uF 16V X5R | C15, C16 | 2 | $0.0813 | $0.1626 |
| 10uF 10V X7R | C17, C18 | 2 | $0.0823 | $0.1646 |
| 4.7uF 16V X7R | C20 | 1 | $0.0543 | $0.0543 |
| 1uF 25V X7R | C25, C27 | 2 | $0.0082 | $0.0164 |
| 27pF 50V C0G | C30, C31 | 2 | $0.0040 | $0.0080 |
| 10nF 50V X7R | C33 | 1 | $0.0039 | $0.0039 |
| 10uF 25V X7R | C45 | 1 | $0.0639 | $0.0639 |
| 1uF 50V X7R | C46, C48, C49 | 3 | $0.0158 | $0.0474 |
| 2.2uF 100V X7R | C57, C59 | 2 | $0.2647 | $0.5294 |
| 100nF 100V X7R | C58, C60 | 2 | $0.0113 | $0.0226 |
| 100nF 100V X7R | C61 | 1 | $0.0266 | $0.0266 |
| 220pF 50V C0G | C65-C67 | 3 | $0.0070 | $0.0210 |
| MMSZ5245B 15V | D1 | 1 | $0.0367 | $0.0367 |
| SMCJ30CA | D2 | 1 | $0.3995 | $0.3995 |
| LED green (LTST-C191KGKT) | D3-D7 | 5 | $0.0198 | $0.0990 |
| BAT54WS | D8 | 1 | $0.1404 | $0.1404 |
| US1D | D9, D10 | 2 | $0.1145 | $0.2290 |
| LED red (FAULT) | D11 | 1 | $0.2165 | $0.2165 |
| LED green (RUN) | D12 | 1 | $0.2490 | $0.2490 |
| 15A ATO 32VDC | F1 | 1 | $0.1175 | $0.1175 |
| Fuse holder for F1 (Littelfuse 178.6165) | F1 | 1 | $2.3123 | $2.3123 |
| 220R@100MHz | FB1 | 1 | $0.0150 | $0.0150 |
| Heatsink | HS1 | 1 | not priced | not priced |
| Screw terminal 2-pin 5.08mm (24V_IN, MOTOR) | J1, J6 | 2 | $1.0633 | $2.1266 |
| JST PH 4-pin (UART, I2C_DISPLAY) | J2, J3 | 2 | $0.0409 | $0.0818 |
| SWD 2x5 1.27mm | J4 | 1 | $1.6398 | $1.6398 |
| EXT_CTRL 6-pin 3.81mm | J5 | 1 | $1.3727 | $1.3727 |
| JST PH 5-pin (ENCODER) | J7 | 1 | $0.0533 | $0.0533 |
| Pin header 1x4 2.54mm (OLED_I2C) | J8 | 1 | $0.0258 | $0.0258 |
| 68uH | L1 | 1 | not priced | not priced |
| 2.2uH | L2 | 1 | $1.4753 | $1.4753 |
| SUD50P06-15 | Q1 | 1 | $3.4260 | $3.4260 |
| 2N7002 | Q2, Q7 | 2 | $0.0155 | $0.0310 |
| BSC040N08NS5 | Q3-Q6 | 4 | $1.3060 | $5.2240 |
| 47k 1% | R1 | 1 | $0.0033 | $0.0033 |
| 1M 1% | R2, R56, R75 | 3 | $0.0015 | $0.0045 |
| 100k 1% | R3, R4, R8, R9, R35, R58, R80 | 7 | $0.0020 | $0.0140 |
| 453k 1% | R5 | 1 | $0.0016 | $0.0016 |
| 49.9k 1% | R6 | 1 | $0.0022 | $0.0022 |
| 301k 1% | R7 | 1 | $0.0015 | $0.0015 |
| 10k 1% | R10, R15, R23, R25, R27, R29, R36-R43, R45, R47, R49, R51, R52, R55, R57, R63 | 22 | $0.0017 | $0.0374 |
| 4.7k 1% | R11, R19, R20, R31-R34, R65, R67, R69 | 10 | $0.0016 | $0.0160 |
| 1.5k 1% | R12 | 1 | $0.0015 | $0.0015 |
| 680R 1% | R13 | 1 | $0.0020 | $0.0020 |
| 1k 1% | R14, R21, R22, R24, R26, R28, R30, R66, R68, R70, R76-R78 | 13 | $0.0015 | $0.0195 |
| 100k 0.1% | R16 | 1 | $0.0196 | $0.0196 |
| 6.8k 0.1% | R17 | 1 | $0.0323 | $0.0323 |
| 100R 1% | R18, R79 | 2 | $0.0016 | $0.0032 |
| 10R 1% | R44, R46, R48, R50 | 4 | $0.0036 | $0.0144 |
| 30.1k 1% | R53 | 1 | $0.0016 | $0.0016 |
| 27k 1% | R54 | 1 | $0.0018 | $0.0018 |
| 8.2k 1% | R59 | 1 | $0.0020 | $0.0020 |
| 1mR shunt 4-terminal | R62 | 1 | not priced | not priced |
| 10k NTC | R64 | 1 | $0.0364 | $0.0364 |
| 1k 0.1% | R71, R74 | 2 | $0.0279 | $0.0558 |
| 18.7k 0.1% | R72 | 1 | $0.0206 | $0.0206 |
| 1.07k 0.1% | R73 | 1 | $0.0300 | $0.0300 |
| 10k potentiometer | RV1 | 1 | $0.8435 | $0.8435 |
| RESET | SW1 | 1 | $0.5748 | $0.5748 |
| SPDT slide switch (FWD/REV, RUN) | SW2, SW3 | 2 | $4.2679 | $8.5358 |
| Test point red (VIN, 12V, 5V, 3V3) | TP1, TP3-TP5 | 4 | $0.4706 | $1.8824 |
| Test point black (GND) | TP2, TP6 | 2 | $0.3664 | $0.7328 |
| LM5164DDA | U1 | 1 | $5.9532 | $5.9532 |
| TPS62133 | U2 | 1 | $1.8026 | $1.8026 |
| AP7361C-33E | U3 | 1 | $1.2018 | $1.2018 |
| STM32G431CBT6 | U4 | 1 | $4.1653 | $4.1653 |
| 74HC14 | U5 | 1 | $0.0979 | $0.0979 |
| 74LVC1G11 | U6-U10 | 5 | $0.1696 | $0.8480 |
| HIP4082IBZ | U11 | 1 | $2.4767 | $2.4767 |
| LM393DR | U12 | 1 | $0.0590 | $0.0590 |
| 74LVC14APW | U13 | 1 | $0.1429 | $0.1429 |
| INA240A2D | U14 | 1 | $2.1918 | $2.1918 |
| LM339 | U15 | 1 | $0.2296 | $0.2296 |
| 24MHz | Y1 | 1 | $0.4006 | $0.4006 |
| **Total Component Cost ** | | **206** | | **$61.18** |



## Project Files

```text
DC_Motor_Controller
│
├── DC_Motor_Controller.kicad_pro
├── DC_Motor_Controller.kicad_sch
├── DC_Motor_Controller.kicad_pcb
├── DC_Motor_Controller-BOM.csv
├── DC_Motor_Controller-JLCPCB-BOM.csv
├── DC_Motor_Controller-JLCPCB-BOM-links.csv
├── DC_Motor_Controller-F_Cu.gbr
├── DC_Motor_Controller-B_Cu.gbr
├── DC_Motor_Controller-F_Mask.gbr
├── DC_Motor_Controller-B_Mask.gbr
├── DC_Motor_Controller-F_Paste.gbr
├── DC_Motor_Controller-B_Paste.gbr
├── DC_Motor_Controller-F_Silkscreen.gbr
├── DC_Motor_Controller-B_Silkscreen.gbr
├── DC_Motor_Controller-Edge_Cuts.gbr
├── DC_Motor_Controller-job.gbrjob
├── DC_Motor_Controller-PTH.drl
├── DC_Motor_Controller-NPTH.drl
└── README.md
```
