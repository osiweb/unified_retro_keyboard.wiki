# Notes for Through Hole Encoder Rev 3.0

#Bill of Materials, Rev 3.0
| Designators | Qty | Description |
|--------------|-----|-------------|
| C1–C5 | 5 | Capacitor – 0.1 uF – Through-Hole (C_Disc_D3.0mm_W1.6mm_P2.50mm) |
| D1–D16* | 27 | Typically not populated. See Note 1. Diode – 1N4148 – Through-Hole (D_DO-35_SOD27_P7.62mm_Horizontal_bypassed) |
| D17–D27 | 27 | Diode – 1N4148 – Through-Hole (D_DO-35_SOD27_P7.62mm_Horizontal) |
| J1 | 1 | Connector – Apple 2 – Through-Hole (DIP-16_W7.62mm_Socket) |
| J2 | 1 | Connector – Apple 1 – Through-Hole (DIP-16_W7.62mm_Socket) |
| J3 | 1 | Connector – UART – Through-Hole (PinHeader_1x04_P2.54mm_Horizontal) |
| J4 | 1 | Connector – Outputs – Through-Hole (PinHeader_1x05_P2.54mm_Horizontal) |
| J5 | 1 | Connector – ISP header – Through-Hole (PinHeader_2x03_P2.54mm_Horizontal) |
| J6 | 1 | Switch – Keyboard – Through-Hole (kbd_header_and_mounting_holes) |
| J7 | 1 | Connector – SOL-20 – Through-Hole (SOL20-header-vertical) |
| R3 | 1 | Resistor – 470 Ω – Through-Hole (R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal) |
| RN1 | 1 | Resistor Network – 4.7 kΩ – Through-Hole (R_Array_SIP9) |
| SW1 | 1 | Switch – Options – Through-Hole (SW_DIP_SPSTx08_oriented_backward) |
| U1 | 1 | IC – ATmega328P – Through-Hole (DIP-28_W7.62mm) |
| U2 | 1 | IC – 74LS166 – Through-Hole (DIP-16_W7.62mm) |
| U3–U4 | 2 | IC – 74LS138 – Through-Hole (DIP-16_W7.62mm) |
| U5 | 1 | IC – 74LS04 – Through-Hole (DIP-14_W7.62mm) |

Notes
1. D1-D16 are shorted by on the PCB.  Do not populate D1-D16 for keyboards that have a diode per key or diode per row.  These diodes are for keyboard matrices that do not have any diodes installed.  These diodes provide a diode per row to prevent conflicting row drivers, and reducing the ghost key problem.

# Fuse settings