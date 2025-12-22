# mk21-ring-leds-pcb
![Render](images/render.png)
We needed a simpler way to wire up the leds under the ring encoder.
- This PCB has 16 `SK6805-EC14` LEDs, and a pair of 0.5mm pitch, 4-pin FFC connectors.
- There are test pads for each part of the circuit - DI, DO, 5V, GND
- The connector pinouts are mirrored, so on the left half you can plug the custom FFC in without twisting the cables around (in theory).
- Also, the connectors are also double-sided - you can plug the cable in both ways (gold fingers up or down).
- This is a risky setup in some senses, but for prototyping I'll accept it.


# Bill of Materials (BOM)

| Designator(s) | Footprint | Quantity | Value | LCSC Part # |
|--------------|-----------|----------|-------|-------------|
| J1, J2, J3, J4 | TestPoint_Pad_D1.0mm | 4 | Conn_01x01 |  |
| U1, U10, U11, U12, U13, U14, U15, U16, U2, U3, U4, U5, U6, U7, U8, U9 | LED-SMD_4P-L1.4-W1.4-TL | 16 | SK6805-EC14_C2909055 | C2909055 |
| U17, U18 | FPC-SMD_FH34SRJ-4S-0.5SH-50 | 2 | FH34SRJ-4S-0_5SH(50) | C596732 |

# Ordering note
The `SK6805-EC15` now falls under standard PCBA at JLCPCB and for this board increases cost by ~CAD$30.  To avoid that, I discovered that `SK6805-EC14` are allowed under economic PCBA.  The only practical difference between the two is the package size is 0.1x0.1mm smaller, and the PWM frequency is 4khz (EC15 is 1khz).

The reasoning, I think, is that technically the LEDs need baking prior to soldering, and this is only available for standard PCBA.  I have done dozens of boards without the baking, and as I am not intending this for mass consumption, accept the risk.

Also, it's important to use the Hirose `FH34SRJ-4S-0_5SH(50)` connectors, as they have the top/bottom pins.

# Images
![In Model](images/in-model.png)

![PCB Layout](images/pcb-layout.png)

![Schematic](images/schematic.png)
