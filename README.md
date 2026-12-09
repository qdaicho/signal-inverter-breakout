# MC signal inverter breakout

**Current SMA revision:** [Wide-trace board, connector fit check, render and matching Candle files](sma-wide/README.md). The wire-input board below uses the earlier machining files.
A **34 × 27 mm** through-hole analog inverter built around an **OP177 in PDIP-8**, two **4.99 kΩ** resistors, and a **±15 V** supply. The nominal gain is −1. The solder-side copper carries the MC mark.

![KiCad 3D render showing the installed OP177 and two axial resistors](renders/assembled.jpg)

## Start here

**Original through-hole board with two cutters:** use the [30° V-bit and 0.80 mm corn end mill jobs](double-sided/two-tool/README.md).

**Machining with only a V-bit?** Use the [surface-wired variant](v-bit-only/README.md) and its [single Candle file](v-bit-only/Candle/01-vbit-isolation.nc). The drilled version shown above uses a V-bit, drills, and an end mill.

| Task | Open |
| --- | --- |
| Mill with just a 30° V-bit, including on double-sided stock | [One-job surface-wired version](v-bit-only/README.md) |
| Send through-hole milling jobs to Candle on double-sided stock | [Candle file list and run order](double-sided/cam/README.md) |
| Set up the spoilboard, flip, and check registration | [Double-sided milling and assembly guide](double-sided/README.md) |
| Inspect the mirrored layers and paths in FlatCAM | [Double-sided FlatCAM project](double-sided/MC-inverter-double-sided.FlatPrj) |
| Review or edit the circuit board in KiCad | [KiCad PCB](signal_inverter.kicad_pcb) and [local footprints](Inverter.pretty/) |
| View the copper under the components | [KiCad solder-side render](renders/solder-side.jpg) |
| Mill single-sided stock with a bare component face | [Separate single-sided job set](cam/README.md) |

The KiCad renders use the standard PDIP and axial-resistor 3D models and show copper reconstructed from the double-sided CAM geometry. The render labels are for orientation. The machining files do not cut them. The case-mounted BNC, wiring, ground-stitch wires, and supply bypass capacitors are fitted by hand.

## Assembly and wiring

| Ref | Part or connection |
| --- | --- |
| U1 | OP177, PDIP-8. Align pin 1 to the square solder-side pad. |
| R1, R2 | Matched 4.99 kΩ axial metal-film resistors, 7.62 mm lead spacing. |
| J1, J2 | Signal input and input return. |
| J3, J4 | Signal output and output return. |
| J5, J6, J7 | +15 V, −15 V, and 0 V supply common, respectively. |

Wire the BNC center to the desired signal pad and the shell to its paired return. For the double-sided board, solder solid tinned wire through **J4 and J7 on both faces** to bond the top ground plane. The holes are unplated. Fit a 100 nF bypass capacitor from each supply rail to common with short leads at U1. Those capacitors use hand wiring.

Use a low-impedance source and a high-impedance load. At 2 Vpp, the OP177's minimum specified slew rate gives an approximate sine-wave ceiling of 16 kHz. Allow margin for low distortion. [OP177 data sheet](https://www.analog.com/media/en/technical-documentation/data-sheets/op177.pdf#page=3)

## Verification

KiCad reports zero DRC violations and zero unconnected pads in the editable PCB. The two-sided copper pours and keepouts are defined in the CAM project. The geometric CAM checks matched all 19 component holes and gave **0.3395 mm** minimum residual plane clearance after registration and machining allowances. Check cutter width, flip registration, and electrical continuity on the actual blank before assembly. [Component-side verification](double-sided/verification.json) · [Solder-side verification](double-sided/bottom-verification.json)
