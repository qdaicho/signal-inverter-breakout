# V-bit-only options

The [surface-wired variant](v-bit-only/README.md) avoids drilling and cutout and runs with one V-bit file. The original PCB has through-hole parts, unplated registration holes, and a through-cut perimeter. The genuine V-bit jobs are **`02-solder-isolation.nc`** and **`06-component-plane.nc`** in [the double-sided job set](double-sided/cam/README.md), plus **`01-isolation.nc`** in [the single-sided set](cam/README.md). The component, registration, and profile jobs require the tools listed for them. The original through-hole board retains the mixed-tool workflow.

## Geometry check

The specified engraving cutter has a **30° included angle** and a **0.10 mm flat tip**. Its ideal cutting width is `0.10 + 2 × depth × tan(15°)` in millimeters, assuming the cutting edge extends to that depth.

| Check | Nominal result |
| --- | --- |
| Width at the 0.05 mm isolation depth | 0.127 mm |
| Width at the entry face for a 2.0 mm plunge | 1.172 mm |
| Width at the exit face of 1.6 mm stock for that plunge | 0.314 mm |
| Entry diameter if the 0.8 mm exit hole were interpolated from one face | 1.657 mm |
| Radial solder land remaining on a nominal 1.74 mm DIP pad before machining error | 0.041 mm |

A tapered bore also compromises the snug cylindrical fit used to locate the blank on the spoilboard. The existing perimeter path has compensation for a 2.0 mm cylindrical cutter. Tool substitution would change the board profile and edge shape. [Engraving tool guidance](https://support.bantamtools.com/hc/en-us/articles/115001656913-Engraving-Bit-Isolation-Milling)

To evaluate a one-cutter redesign, identify the exact tool model, included angle, tip width and usable cutting length. The cutter must be rated for through-cutting copper-clad laminate. A different cutter and board geometry would need new hole, pad-land, registration, and outline checks before supplying Candle files.
