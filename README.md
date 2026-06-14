# USB-C to UART Converter — CP2102N

A compact USB 2.0 Type-C to UART bridge PCB based on the **Silicon Labs CP2102N** (QFN-28). Designed in **KiCad 9.0**.

---

## Overview

This board converts USB-C to a 5-pin UART header, suitable for microcontroller programming, serial debugging, and embedded system development. It includes onboard ESD protection and status LEDs.

| Attribute        | Detail                              |
|-----------------|-------------------------------------|
| IC               | CP2102N-Axx-xQFN28 (USB–UART bridge) |
| USB Connector    | USB 2.0 Type-C Receptacle (16P)     |
| UART Connector   | 5-pin 2.54mm header (J1)            |
| ESD Protection   | PRTR5V0U2X (D1)                     |
| Decoupling Caps  | 100nF × 4 (C2, C3, C4, C5)         |
| Status LEDs      | D3, D5 with 1kΩ current limiters    |
| PCB Tool         | KiCad 9.0                           |
| Layers           | 2-layer                             |

---

## Repository Structure

```
├── hardware/                  # KiCad project files
│   ├── usb_c_uart.kicad_sch   # Schematic
│   ├── usb_c_uart.kicad_pcb   # PCB layout
│   ├── usb_c_uart.kicad_pro   # Project settings
│   └── usb_c_uart.kicad_prl   # Local project settings
│
├── manufacturing/
│   ├── gerbers/               # Gerber files for PCB fabrication
│   │   ├── usb_c_uart-F_Cu.gbr
│   │   ├── usb_c_uart-B_Cu.gbr
│   │   ├── usb_c_uart-F_Mask.gbr
│   │   ├── usb_c_uart-B_Mask.gbr
│   │   ├── usb_c_uart-F_Paste.gbr
│   │   ├── usb_c_uart-B_Paste.gbr
│   │   ├── usb_c_uart-F_Silkscreen.gbr
│   │   ├── usb_c_uart-B_Silkscreen.gbr
│   │   ├── usb_c_uart-Edge_Cuts.gbr
│   │   └── usb_c_uart-job.gbrjob
│   └── drill/                 # Drill files
│       ├── usb_c_uart-PTH.drl
│       └── usb_c_uart-NPTH.drl
│
└── docs/                      # Documentation and images
```

---

## Bill of Materials (BOM)

| Ref       | Value / Part              | Description                        | Qty |
|-----------|---------------------------|------------------------------------|-----|
| U1        | CP2102N-Axx-xQFN28        | USB to UART Bridge, QFN-28         | 1   |
| J2        | USB_C_Receptacle_USB2.0_16P | USB 2.0 Type-C Receptacle        | 1   |
| J1        | Conn_01x05_Pin            | 5-pin 2.54mm UART header           | 1   |
| D1        | PRTR5V0U2X                | USB ESD protection, SOT-363        | 1   |
| D3, D5    | LED                       | Status LEDs                        | 2   |
| C2–C5     | 100nF                     | Decoupling capacitors              | 4   |
| R1, R2    | 1KΩ                       | LED current limiters               | 2   |
| R4, R6, R7, R8, R9 | 1kΩ           | Pull-up / signal resistors         | 5   |

---

## UART Header Pinout (J1)

| Pin | Signal |
|-----|--------|
| 1   | GND    |
| 2   | +5V (VBUS) |
| 3   | TXD    |
| 4   | RXD    |
| 5   | RTS/CTS (optional) |

---

## How to Open in KiCad

1. Install [KiCad 9.0](https://www.kicad.org/download/)
2. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/usb-c-uart-cp2102n.git
   ```
3. Open `hardware/usb_c_uart.kicad_pro` in KiCad

---

## PCB Fabrication

The `manufacturing/gerbers/` folder contains all files needed to order PCBs from any standard fabrication house (JLCPCB, PCBWay, etc.).

Recommended stackup for 2-layer boards:
- FR-4, 1.6mm thickness
- 1oz copper
- HASL or ENIG finish
- Green soldermask

---

## License

This project is released under the [CERN Open Hardware Licence v2 – Permissive (CERN-OHL-P)](https://ohwr.org/cern_ohl_p_v2.txt).

---

## Author

Karan — Electrical/Electronics Engineer  
[IEEE Publication](https://ieeexplore.ieee.org) | Pakistan
