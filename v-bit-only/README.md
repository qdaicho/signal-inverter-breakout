# MC inverter for one 30° V-bit

This variant uses **one shallow machining job on one face**. Use the copper-clad blank at its existing size. The OP177 and both axial resistors solder to surface lands, so there are no component holes, registration holes, vias, flip, or perimeter cut. The required board area is **34 × 27 mm**. A larger blank will remain larger after milling.

![Copper preview showing the surface lands, ground pour, and MC engraving](copper-preview.svg)

- **Candle:** [01-vbit-isolation.nc](Candle/01-vbit-isolation.nc)
- **Editable source:** [MC-surface-wire.kicad_pcb](MC-surface-wire.kicad_pcb) and [local footprints](SurfaceWire.pretty/)
- **Checks:** [Swept-copper and net verification](verification.json)

## Mill in Candle

1. Use a flat blank at least 34 × 27 mm. Double-sided stock is fine because all 19 lands and all component leads stay on the machined face. Keep the back copper insulated from the case and leads. The opposite face has no electrical connection in this design.
2. Set **XY zero at the lower-left of the 34 × 27 mm area**. +X goes right and +Y goes away from you. Keep clamps and screws outside the cutting envelope, with clearance for the spindle and every raised move.
3. Fit the **30° included-angle V-bit with a 0.10 mm flat tip**. Set Z zero at the copper surface. Check a groove on scrap at **−0.05 mm**. The nominal width is **0.127 mm**. The file requests 12,000 rpm, 100 mm/min cutting feed and 35 mm/min plunge.
4. Open only [01-vbit-isolation.nc](Candle/01-vbit-isolation.nc). Its nominal swept copper envelope runs **X1.747–32.578 mm and Y2.747–25.753 mm**. Preview and air-cut it before machining. Stop if test engraving leaves copper bridges or widens visibly. The file finishes with the spindle off and only cuts to **Z−0.05 mm**.

## Mount and wire the parts

Keep U1 **upright, with its notch toward the square pin-1 land**. Dry-fit the PDIP body on an insulating spacer or secure it with nonconductive adhesive. Form the legs as needed so they land flat, or solder short tinned wire links from the package pins to their matching numbered lands. Keep the pin-2 link especially short and clear of adjacent copper. The numbered lands follow normal **top-view** DIP numbering. Inspect the underside of the package for concealed solder bridges.

Lay the two **4.99 kΩ** axial resistors horizontally and form the leads to lie flat on their respective lands. Strip and tin the BNC and supply wires, solder them flat to the labeled lands, and provide strain relief. Add **100 nF** bypass capacitors from each supply rail to the adjacent circuit ground connection near U1.

| Lands | Connection |
| --- | --- |
| J1, J2 | BNC input center and input return |
| J3, J4 | Output signal and return |
| J5, J6, J7 | +15 V, −15 V, and 0 V common |

The large remaining copper area on the milled face is circuit ground. Check continuity from J7 to J2, J4, and U1 pin 3. With power disconnected, check for unintended shorts between the rails, ground, signal pads, and adjacent package lands. R1 and R2 intentionally connect their respective signal nodes to the summing node through 4.99 kΩ. Seal or insulate the blank edge if the case can touch either face.

The saved KiCad board has 19 surface lands and no drills. Its board edge describes the required working area. The Candle file contains only the isolation paths and MC engraving. The copper preview and verification reflect the actual V-bit sweep and remaining ground pour. No physical test cut or electrical measurement has been performed.

[Project home](../README.md) · [Why the original drilled PCB needs other cutters](../V-BIT-ONLY.md)
