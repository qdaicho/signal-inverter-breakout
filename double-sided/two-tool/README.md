# Original through-hole board with two cutters

Use the original **34 × 27 mm** double-sided MC PCB and 1.6 mm laminate. This Candle set uses the **Genmitsu 30° V-bit with a 0.10 mm tip** and the **0.80 mm cutting-diameter corn end mill** from the Genmitsu C08 set. The corn cutter has a 1/8 inch shank. Verify the cutting diameter at the flutes or on the packaging before selecting it. [Genmitsu C08 dimensions](https://www.sainsmart.com/products/sainsmart-genmitsu-nano-blue-coat-cnc-router-bits)

| Order | Load in Candle | Cutter and operation |
| --- | --- | --- |
| 1 | [01-registration-corn.nc](01-registration-corn.nc) | 0.80 mm corn end mill. Mill two 3.20 mm nominal pockets into the spoilboard to Z−4.0 mm. |
| 2 | [02-solder-isolation.nc](02-solder-isolation.nc) | 30° V-bit. Isolate traces and MC at Z−0.05 mm. |
| 3 | [03-component-holes-corn.nc](03-component-holes-corn.nc) | 0.80 mm corn end mill. Helically mill 12 × 0.95 mm and 7 × 1.00 mm bores to Z−2.0 mm. |
| **Stop** | [04-STOP-FLIP.txt](04-STOP-FLIP.txt) | Follow the physical flip and spindle-off checks. Keep this checklist outside Candle. |
| 6 | [06-component-plane.nc](06-component-plane.nc) | 30° V-bit. Clear the component-side plane at Z−0.05 mm. |
| 7 | [07-outline-corn.nc](07-outline-corn.nc) | 0.80 mm corn end mill. Cut the outline to Z−2.0 mm in 0.25 mm steps, leaving four tabs. |

Repeated cutter changes use the same two cutters. Never combine these jobs with the original drill and 2 mm profile files.

## Set up and test on scrap

- Confirm that your sender and controller preview **G17** XY-plane helical motion correctly. The hole jobs use **G3 with simultaneous Z motion** and incremental I/J arc offsets. Check a scrap hole with the actual cutter, then fit a DIP and resistor lead before milling your board. The bore diameters are nominal and are sensitive to cutter runout. The files request 12,000 rpm. Component hole helices run at 16 mm/min, and the final outline runs at 65 mm/min.
- Use two smooth **1/8 inch (3.175 mm)** shanks as temporary locating pins. They are fixture aids and are never run in the spindle. On scrap, verify that the nominal **3.20 mm** pockets take both shanks by hand, with little sideways play. Stop if the fit binds or rattles. Use a spoilboard thick enough to accept the 4 mm depth below the copper.
- The registration centers stay at **X5 Y33** and **X33 Y33**. Follow the [same XY zero, flip, pin removal, and spindle-off check](../README.md). Re-zero Z on the copper after each tool change and after the flip. The 0.80 mm profile tool center spans **X1.6–36.4 and Y1.6–29.4 mm**. Keep clamps clear of the cutter and spindle.

## Checked geometry

The original KiCad electrical layout, pads, 19 component-hole centers, and finished outline are retained. The smaller bores were enlarged to 0.95 mm so the 0.80 mm cutter has room to interpolate helically. Nominal minimum solder land is **0.395 mm**. The component-side plane clearance still allows **0.3395 mm** minimum after the same registration and machining allowances. The registration pockets and profile sweep have **1.6 mm** nominal separation. The two V-bit files are byte-for-byte copies from the original job set.

No test cut has been run on your machine. The original FlatCAM project is a geometry reference. Its embedded drilling and profile jobs belong to the earlier tool set. [Verification](verification.json) · [Original PCB and assembly](../../README.md)
