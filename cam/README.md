# Candle files for single-sided stock

**V-bit file: `01-isolation.nc`.** The complete job requires the drills and outline cutter shown below. [V-bit-only geometry check](../V-BIT-ONLY.md)

This is the alternate setup for a 1.6 mm blank with a **bare component face**. Clamp it copper-side up and keep it in one orientation. Use the [double-sided jobs](../double-sided/cam/README.md) for stock with copper on both faces.

Load each `.nc` individually in Candle. Keep XY zero fixed across tool changes and reset Z at the copper surface.

| Order | File | Tool and depth |
| --- | --- | --- |
| 1 | [01-isolation.nc](01-isolation.nc) | 30° V-bit, 0.10 mm flat tip, −0.05 mm |
| 2 | [02-drill-0.8mm.nc](02-drill-0.8mm.nc) | 0.8 mm drill, −2.0 mm |
| 3 | [03-drill-0.9mm.nc](03-drill-0.9mm.nc) | 0.9 mm drill, −2.0 mm |
| 4 | [04-drill-1.0mm.nc](04-drill-1.0mm.nc) | 1.0 mm drill, −2.0 mm |
| 5 | [05-outline-2mm.nc](05-outline-2mm.nc) | 2.0 mm end mill, −2.0 mm in 0.5 mm passes |

Use a spoilboard and leave room for the end mill around the tool-center envelope X1–37 and Y1–30. The finished board spans X2–36 and Y2–29. Verify the V-bit groove on scrap and cut the retention tabs by hand after milling. [FlatCAM project](MC-inverter-one-sided.FlatPrj) · [Project home](../README.md)
