# LDC2112 Breakout: changes

## Rev A: cleanup before first order (December 2026)

The starting point was the original hand-made design (not published here). Everything below was done in one review pass with an AI assistant (Claude, by Anthropic). Nothing has been tested on hardware yet.

### Board errors fixed
- **Board outline** wasn't closed: the right edge started at y=64 instead of 64.5, leaving a 0.5 mm stub at the top-right corner. It's now one closed 54.5 × 36.5 mm rectangle.
- **Duplicate breakaway holes:** three holes on the horizontal break line were doubled. Removed.
- **Missing drill:** pin 1 of the bottom sensor header had turned into a surface pad. Restored.
- **Duplicate references:** both sensor caps were `CSensor0`. They are now C12 and C13.
- **Unnamed parts:** the mounting holes, sensor headers and coils now have references (H1–H4, J3, J4, L1, L2).
- **Coil via:** the outer via of each coil sat 0.015 mm from the next winding segment. The via pad is now 0.98 mm so it joins that segment (it's the same copper node).

### Break lines
- The perforation-only lines (63 holes drilled through solid board) are replaced by 1.0 mm milled slots with six short tabs (MB1–MB6).
- Each tab has two rows of 0.5 mm holes at 0.8 mm pitch, one row 0.25 mm inside each piece's edge, so both pieces can end up flush.
- The corner tabs are shortened so their holes stay clear of the mounting-hole keep-out areas.
- Copper-to-edge clearance rule raised from 0 to 0.3 mm so the ground pour stays off the milled edges.

### Sensor coils
- The coils were loose tracks on a net called `3`, which DRC reads as IN0/IN1 shorted to COM. Each coil is now a footprint (L1, L2) using KiCad's net-tie feature (pad 1 = INx, pad 2 = COM), with the WEBENCH copper unchanged.
- The coil footprint marks its two pin-1 vias as joined inside the part, and its COM pad sits on the start of the winding.
- Inductance calculated from the actual copper: about 7.06 µH on this 1.6 mm board, versus about 8.77 µH with the 4 mil layer gap WEBENCH assumed.

### Circuit changes
- **C8, C9:** 220 pF to 470 pF (C0G). The estimated Q and Rp at 220 pF were close to the LDC2112's upper limits.
- **C8, C9 return:** moved from GND to COM, so each tank sits directly between INn and COM as in the LDC2112 datasheet. C7 still bypasses COM to GND.
- **C12, C13** (caps at the coils): do not fit. TI recommends the tank cap close to the INn pin.
- **Sensor parts in schematic:** J3, J4, C12, C13, L1 and L2 are now schematic symbols, so they show up in the BOM (C12/C13 as DNP, L1/L2 excluded as PCB copper).

### Layout
- All main-board tracks and vias ripped up and re-routed: 613 segments / 23 vias before (including coils), about 265 segments / 38 vias now, 14 of which stitch ground to the bottom pour.
- C5 and C6 rotated 180° so each cap's +1V8 pad faces U1 pin 4 and its GND pad faces U1 pin 2.
- The four EXIT signals (U3 to J1 pins 5–8) run as straight parallel tracks on the bottom layer.
- Widths: signals 0.2 mm, VCC / +1V8 / ground stubs 0.3 mm, vias 0.6/0.3 mm.

### Housekeeping
- Project footprint library `Breakout.pretty` (coil and three tab variants) with its `fp-lib-table`.
- Sensor headers rebuilt from KiCad's standard pin header; caps use the standard 0402 footprint.
- Silkscreen labels IN0/COM and IN1/COM next to the sensor headers.

### Not changed
U3 stays in its original orientation (rotating it would reverse the EXIT pin order to J1). The small R4/R7 labels and a few existing silkscreen overlaps were left as designed.
