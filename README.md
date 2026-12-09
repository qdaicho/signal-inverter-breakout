# MC signal inverter breakout

**Already completed 01 and 02?** [Resume with the faster 03, 06 and 07 files](sma-wide/candle/fast/README.md). Run 03 with the corn mill, flip once, run 06 with the V-bit, then finish with 07 and the corn mill.

The current **34 × 27 mm SMA board** is a unity-gain inverter built around a through-hole OP177 and two 4.99 kΩ resistors. The input and output SMA jacks share ground. Two wire pads accept the ±15 V supply rails.

[![KiCad component-side render showing both edge-launch SMA jacks, the OP177, two axial resistors, and power pads J5 and J6](sma-wide/assembled.jpg)](sma-wide/assembled.jpg)

In this view, **signal enters on the left** beside R1 and **exits on the right**. J5 is +15 V and J6 is −15 V. Select the image to view it full size.

| Current SMA board | File |
| --- | --- |
| Check your connector against the footprint | [Printable 1:1 fit guide](sma-wide/fit-check.svg) |
| Check milling tolerances, tool swaps, and the board flip | [SMA assembly and milling guide](sma-wide/README.md) |
| Load the five jobs into Candle | [SMA two-cutter files](sma-wide/candle/) |
| Open the design in KiCad | [MC-SMA board](sma-wide/MC-SMA.kicad_pcb) |

## Earlier wire-input board

![Earlier wire-input board with the OP177 and resistors installed](renders/assembled.jpg)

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

### Wire-input assembly and wiring

| Ref | Part or connection |
| --- | --- |
| U1 | OP177, PDIP-8. Align pin 1 to the square solder-side pad. |
| R1, R2 | Matched 4.99 kΩ axial metal-film resistors, 7.62 mm lead spacing. |
| J1, J2 | Signal input and input return. |
| J3, J4 | Signal output and output return. |
| J5, J6, J7 | +15 V, −15 V, and 0 V supply common, respectively. |

Wire the BNC center to the desired signal pad and the shell to its paired return. For the double-sided board, solder solid tinned wire through **J4 and J7 on both faces** to bond the top ground plane. The holes are unplated. Fit a 100 nF bypass capacitor from each supply rail to common with short leads at U1. Those capacitors use hand wiring.

Use a low-impedance source and a high-impedance load. At 2 Vpp, the OP177's minimum specified slew rate gives an approximate sine-wave ceiling of 16 kHz. Allow margin for low distortion. [OP177 data sheet](https://www.analog.com/media/en/technical-documentation/data-sheets/op177.pdf#page=3)

### Wire-input verification

KiCad reports zero DRC violations and zero unconnected pads in the editable PCB. The two-sided copper pours and keepouts are defined in the CAM project. The geometric CAM checks matched all 19 component holes and gave **0.3395 mm** minimum residual plane clearance after registration and machining allowances. Check cutter width, flip registration, and electrical continuity on the actual blank before assembly. [Component-side verification](double-sided/verification.json) · [Solder-side verification](double-sided/bottom-verification.json)
