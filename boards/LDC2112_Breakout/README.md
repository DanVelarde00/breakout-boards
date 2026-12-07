# LDC2112 Inductive Touch Breakout

![Rev A layout](docs/board_render.png)

A small breakout board for Texas Instruments' **LDC2112**, a 2-channel inductive touch chip. Instead of sensing your finger like a capacitive button, it senses a metal surface flexing by a few microns when you press it. That means buttons that work through solid aluminium or steel, with gloves on, with wet or dirty hands, at very low power.

The board carries the LDC2112 plus a 1.8 V regulator and level shifting, so you can talk to it over I2C from an ordinary **3.3 V or 5 V** microcontroller. Two PCB sensor coils sit on snap-off sections, so you can use them attached or break them off and mount them behind your metal panel.

> **Status: designed, not built.** KiCad DRC reports 0 errors and 0 unconnected items, but no boards have been made or tested yet. Treat this as an unverified design.

## What's on the board

| Ref | Part | Job |
|---|---|---|
| U1 | TI LDC2112 (TSSOP-16) | Inductive touch sensing, 2 channels, I2C |
| U2 | MCP1700, 1.8 V LDO | Powers the LDC2112 (it runs at 1.8 V) from VCC |
| Q1, Q2 + R4–R7 | BSS138 + 4.7 kΩ | I2C level shifting (SDA, SCL) between 1.8 V and VCC |
| U3 | TI TXU0304 | Level shifts OUT0, OUT1, INTB (chip to host) and LPWRB (host to chip) |
| L1, L2 | PCB coils | 14-turn, 2-layer hex sensor coils on the snap-off sections |
| C8, C9 | 470 pF C0G | Sensor tank capacitors, right next to U1 |
| H1–H4 | M2.5 holes | Mounting, 24 × 30.5 mm spacing on the main board |

Full parts list: [docs/BOM.csv](docs/BOM.csv).

## Pinout

**J1, host connector (2.54 mm)**

| Pin | Signal | Notes |
|---|---|---|
| 1 | VCC | 3.3 V or 5 V. Also sets the logic level of every J1 signal |
| 2 | GND | |
| 3 | SDA | I2C data, 4.7 kΩ pull-up to VCC on board |
| 4 | SCL | I2C clock, 4.7 kΩ pull-up to VCC on board |
| 5 | OUT0 | Channel 0 button output |
| 6 | OUT1 | Channel 1 button output |
| 7 | INTB | Interrupt output |
| 8 | LPWR | LPWRB input. Pulled high by R8 (normal power mode); drive low for low-power mode |

I2C address: **0x2A** (ADDR is tied low through R3).

**J2, sensor connector on the main board:** 1 IN0, 2 COM, 3 IN1, 4 COM
**J3 / J4, on each snap-off sensor:** 1 IN0 (or IN1), 2 COM

## Snap-off sensors

The two coils are held on by short tabs with two rows of 0.5 mm breakaway holes. The IN/COM traces run across two of the tabs, so the board works as one piece out of the box.

To separate a sensor: snap along one row of holes, then nip or file off the small stub on the other piece. After snapping, the traces are broken, so wire **J2 IN0/COM to J3** and **J2 IN1/COM to J4** with short, twisted wires.

## Sensor tuning (calculated, not measured)

- Coil inductance about **7.1 µH**, calculated from the actual copper for this 1.6 mm, 2-layer board. WEBENCH assumed a much thinner layer gap and gives about 8.8 µH.
- With the 470 pF tank caps the sensors should run at about **2.8 MHz** with no metal target.
- The LDC2112 datasheet asks for 1–30 MHz, Q 5–30 and Rp 350 Ω–10 kΩ **with the metal target in place**. Estimates here: Q about 36 and Rp about 4.4 kΩ in free air, both of which drop once metal is over the coil.
- The metal target should sit close to the coil, typically about 10% of the coil diameter (about 1.4 mm here).
- C12/C13 at the coils are **not fitted**. TI recommends keeping the tank cap near the chip, which is where C8/C9 are.

Check the real numbers with TI's Sensing Solutions EVM GUI or an LCR meter once a board exists, and adjust C8/C9 if needed.

## Making it

- **PCB:** 2 layers, 1.6 mm, 1 oz copper. Minimum track/space 0.2/0.2 mm, vias 0.6/0.3 mm. Outline 54.5 × 36.5 mm with 1.0 mm milled slots inside the outline (break lines) and 0.5 mm unplated breakaway holes. Most fabs handle these with no special request.
- **Files:** open `LDC2112_Breakout.kicad_pro` in **KiCad 10**. Press **B** to refill the ground pour, then use File → Fabrication Outputs for Gerbers and drill files. Gerbers aren't committed yet since no board has been ordered.
- **Assembly:** two TSSOPs at 0.65 mm pitch and 0603 passives. Hand-solderable with flux and patience, or use your fab's assembly service.

## Design checks

- KiCad DRC: **0 errors, 0 unconnected items**, 8 cosmetic warnings. See [docs/DRC_report.txt](docs/DRC_report.txt); it was generated during cleanup, when the project file was still called `LDC2112_Breakout_clean`.
- The 8 warnings are: J3/J4 "doesn't match library" (fix with Tools → Update Footprints from Library), two small reference labels on R4/R7, and four silkscreen overlaps around J1/Q2, U1 and C5.
- Also checked with a separate script: copper clearance, edge and hole clearance, courtyards, connectivity including the ground pour, and that every pad's net matches the schematic.

## How this was made

Designed by hand by **Dan Velarde**: schematic, part choice, placement, routing, and the sensor coils from TI's WEBENCH Coil Designer.

Before ordering, the design was reviewed and cleaned up with help from an AI assistant (Claude, by Anthropic). That pass:

- fixed DRC errors: an unclosed board outline, duplicated and missing drill holes, a coil via 0.015 mm from a winding, courtyard clashes
- replaced the perforation-only break lines with milled slots and mouse-bite tabs
- turned the coils into net-tie footprints so DRC understands them
- re-routed the main board and flipped C5/C6 so they face the pins they decouple
- calculated the real coil inductance and chose the tank caps
- moved the C8/C9 return from GND to COM, matching the LDC2112 datasheet
- added the sensor parts to the schematic and BOM

Every change is listed in [CHANGES.md](CHANGES.md). None of this has been proven on real hardware yet.

## Known limitations

- Not built or tested.
- Tank cap values come from calculation; expect to tune them.
- No example firmware yet.

## Credits and license

Hardware design licensed under **CERN-OHL-P v2**, see [LICENSE](../../LICENSE).
Standard footprints come from the KiCad libraries (used under the KiCad libraries exception). The LDC2112 symbol and footprint data originally came from TI/Ultra Librarian, and the coil geometry was generated with TI's WEBENCH Coil Designer.
