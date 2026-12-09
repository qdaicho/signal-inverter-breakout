# Candle files for the double-sided board

**For the two-cutter setup**, use the [separate CNC jobs for the 0.80 mm corn end mill](../two-tool/README.md). This directory retains the earlier twist-drill and 2 mm end-mill jobs.

**V-bit files: `02-solder-isolation.nc` and `06-component-plane.nc`.** The complete job requires the other tools shown below. [V-bit-only geometry check](../../V-BIT-ONLY.md)

Open the **seven `.nc` files below individually in Candle**, using **File → Open**. These jobs use absolute metric GRBL coordinates. Preview each file before sending it, keep the same XY datum throughout, and re-zero Z on the copper after each tool change and after the flip.

| Order | File to load in Candle | Tool and depth |
| --- | --- | --- |
| 1 | [01-registration.nc](01-registration.nc) | 2.0 mm drill, pecks to −4.0 mm through stock into spoilboard |
| 2 | [02-solder-isolation.nc](02-solder-isolation.nc) | 30° V-bit with a 0.10 mm flat tip, −0.05 mm |
| 3a | [03a-drill-0.8mm.nc](03a-drill-0.8mm.nc) | 0.8 mm drill, −2.0 mm |
| 3b | [03b-drill-0.9mm.nc](03b-drill-0.9mm.nc) | 0.9 mm drill, −2.0 mm |
| 3c | [03c-drill-1.0mm.nc](03c-drill-1.0mm.nc) | 1.0 mm drill, −2.0 mm |
| **Stop** | [04-STOP-FLIP.txt](04-STOP-FLIP.txt) | Read the checklist, flip the blank, remove both pins, and verify hole alignment with the spindle off. |
| 6 | [06-component-plane.nc](06-component-plane.nc) | Same V-bit, −0.05 mm |
| 7 | [07-outline-2mm.nc](07-outline-2mm.nc) | 2.0 mm end mill, four passes to −2.0 mm with retention tabs |

The stop checklist stays outside Candle. The FlatCAM project, Gerbers, and Excellon files are CAM inputs for inspection and editing. [Milling instructions, XY datum and flip guide](../README.md) · [Project home](../../README.md)
