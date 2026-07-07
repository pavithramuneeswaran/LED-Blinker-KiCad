# LED Blinker PCB — KiCad Design

A simple LED blinker circuit designed as a complete PCB using KiCad. Includes schematic, PCB layout, 3D view, and Gerber manufacturing files.

---

## Circuit Overview

The circuit consists of 3 components:

```
VCC → Connector (J1) → Resistor 330Ω (R1) → LED (D1) → GND
```

- Power is supplied through a 2-pin connector
- A 330Ω resistor limits current to protect the LED
- LED lights up when power is connected

---

## Components

| Reference | Component | Value | Footprint |
|-----------|-----------|-------|-----------|
| J1 | Power Connector | PWR_CONN | PinHeader_1x02_P2.54mm_Vertical |
| R1 | Resistor | 330Ω | R_0805_2012Metric |
| D1 | LED | LED_RED | LED_0805_2012Metric |

---

## PCB Details

- **Layers:** 2 (F.Cu, B.Cu)
- **Board size:** ~30mm x 20mm
- **Software:** KiCad 7/8
- **SMD Components:** Resistor and LED (0805 package)
- **Through-hole:** 2-pin power connector

---

## Project Files

```
LED-Blinker-KiCad/
├── LED_Blinker.kicad_sch     → Schematic file
├── LED_Blinker.kicad_pcb     → PCB layout file
├── gerbers/                  → Manufacturing files
└── README.md
```

---

## Screenshots

### Schematic
<img width="1920" height="1080" alt="Screenshot (483)" src="https://github.com/user-attachments/assets/9f12acd3-4895-427b-b067-1a074a3a752d" />



### PCB Layout
<img width="1920" height="1080" alt="Screenshot (484)" src="https://github.com/user-attachments/assets/98bf8125-b9f7-48de-87fc-a9994cd1e1dd" />


### 3D View
<img width="1920" height="1080" alt="Screenshot (485)" src="https://github.com/user-attachments/assets/cb1fc8ab-485a-4d00-9943-3ab6c9591ea6" />


## Tools Used

- [KiCad EDA](https://www.kicad.org/) — Free and open source PCB design software

---

## License

MIT License — feel free to use and modify this design.
