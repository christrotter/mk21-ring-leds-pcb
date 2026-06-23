# mk21-ring-leds-pcb
![Render](images/render.png)
We needed a simpler way to wire up the leds under the ring encoder.
- This PCB has 16 `SK6805-EC14` LEDs, and a pair of 0.5mm pitch, 4-pin FFC connectors.
- There are test pads for each part of the circuit - GND, 5V, DI, DO
- Rev.2 moved to a bottom-conductors-only connector, and re-ordered the pinout to be the same - and match my standard.

# Bill of Materials (BOM)

| Designator(s) | Footprint | Quantity | Value | LCSC Part # |
|--------------|-----------|----------|-------|-------------|
| J1, J2, J3, J4 | TestPoint_Pad_D1.0mm | 4 | Conn_01x01 |  |
| U1, U10, U11, U12, U13, U14, U15, U16, U2, U3, U4, U5, U6, U7, U8, U9 | LED-SMD_4P-L1.4-W1.4-TL | 16 | SK6805-EC14_C2909055 | C2909055 |
| P1, P2 | FPC-SMD_FH19C-4S-0.5SH | 2 | FH19C-4S-0_5SH(10) | C424650 |

# Ordering note
The `SK6805-EC15` now falls under standard PCBA at JLCPCB and for this board increases cost by ~CAD$30.  To avoid that, I discovered that `SK6805-EC14` are allowed under economic PCBA.  The only practical difference between the two is the package size is 0.1x0.1mm smaller, and the PWM frequency is 4khz (EC15 is 1khz).

The reasoning, I think, is that technically the LEDs need baking prior to soldering, and this is only available for standard PCBA.  I have done dozens of boards without the baking, and as I am not intending this for mass consumption, accept the risk.

# Images
![In Model](images/in-model.png)

![PCB Layout](images/pcb-layout.png)

![Schematic](images/schematic.png)
