# Resume the SMA-wide board after operations 01 and 02

Use these three standalone jobs after the original registration and solder-side isolation cuts. Keep the existing work coordinate system and XY zero. All three jobs use metric absolute XYZ, the XY arc plane, and feed per minute. Each retracts to Z+3 mm, issues M3 S12000, waits five seconds, and ends at Z+3 with M5 and M30. XY positioning between features stays at Z+3. The rapid approach to Z+0.5 is vertical at the feature center and assumes the surface and clamps clear that approach.

| Order | Load in Candle | Tool and setup |
| --- | --- | --- |
| 03 | [Component holes](03-component-holes-corn.nc) | Solder face up, 0.80 mm corn mill. Set Z zero on copper. Mill all 17 holes through to Z−2.00. |
| Flip once | Spindle stopped | Flip left-to-right around X19. Seat the stock on the original X5 Y33 and X33 Y33 pin locations, clamp, then remove the pins. Keep XY zero. With the tip above the copper check J5 at X27 Y25, J6 at X17 Y6 and W1 at X10 Y6. Maximum center miss 0.20 mm. |
| 06 | [Component-side isolation](06-component-isolation.nc) | Component face up, 30° V-bit with 0.10 mm tip. Re-zero Z on copper. Check surface variation within ±0.10 mm. Both isolation contours cut to Z−0.22. |
| 07 | [Tabbed outline](07-outline-corn.nc) | Same face up, 0.80 mm corn mill. Re-zero Z. Eight 0.25 mm passes to Z−2.00, with the four original tabs. |

## Expected machine time

| Job | Original | Fast | Saving |
| --- | ---: | ---: | ---: |
| 03 holes | 36:18 | 11:03 | 69.6% |
| 06 isolation | 8:00 | 3:47 | 52.6% |
| 07 outline | 19:20 | 12:23 | 35.9% |
| Total spindle programs | 1:03:38 | 27:13 | 57.2% |

These are offline estimates at 100% feed override. Each comparison starts at work X0 Y0 Z3 and includes the programmed spin-up, rapid travel, plunges, tab lifts, and cuts. The model uses 1,000 mm/min XY and 300 mm/min Z rapid limits, 20 mm/s² path acceleration, 0.01 mm junction deviation, and 0.002 mm nominal arc chord tolerance. A forward/backward speed pass limits junction and segment speeds. Actual controller lookahead, step resolution, serial buffering, machine settings, and start position change the result. Tool changes, probing and the manual flip take additional time.

## Feeds and cutting load

The C08 is a carbide PCB cutter with a 0.80 mm cutting diameter and 3.175 mm shank. SainSmart documents different spindle capabilities across Genmitsu machines, including approximately 10,000 rpm on many stock units. The installed model, actual loaded rpm, cutter runout, tooth count and GRBL settings were unavailable. S12000 retains the original spindle command. Check that the spindle reaches steady speed during the five-second delay. Exact force and chip load per tooth require measurements and cutter data. [C08 specifications](https://www.sainsmart.com/products/sainsmart-genmitsu-nano-blue-coat-cnc-router-bits) · [Genmitsu spindle and engraving guidance](https://docs.sainsmart.com/article/0oj0xp1d99-fusion-360-quick-start-guide-for-3018-pro-prover-cnc-s-sld) · [GRBL speed and acceleration settings](https://docs.sainsmart.com/article/9m0rbnw6k1-introduction-to-cnc-for-a-total-novice-tuning-gbrl-settings)

| Hole / setting | Helix radius | Feed / pitch per orbit | XY tangent | Axial advance | Equivalent bore-wall feed |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0.95 mm original | 0.075 mm | 16 / 0.04 | 15.94 | 1.35 | 100.97 |
| 0.95 mm candidate | 0.075 mm | 40 / 0.10 | 39.13 | 8.30 | 247.82 |
| **0.95 mm selected** | **0.075 mm** | **24 / 0.08** | **23.66** | **4.02** | **149.86** |
| 1.30 mm original | 0.250 mm | 16 / 0.04 | 15.99 | 0.41 | 41.59 |
| **1.30 mm selected** | **0.250 mm** | **40 / 0.10** | **39.92** | **2.54** | **103.79** |

Feeds are mm/min. Equivalent wall feed is XY tangent feed multiplied by bore radius divided by tool-center orbit radius. This accounts for internal-circle engagement. The selected small-hole helix angle is 9.63° and the large-hole angle is 3.64°. In solid stock, nominal removed volume is approximately 2.85 and 3.37 mm³/min respectively. The fifteen small bores use 25 descending turns each and the two power bores use 20. All retain the original full-depth finish turn at F16. XY positioning distance across the hole sequence falls from 144.38 to 104.09 mm from the assumed starting point.

**06** uses F120 cutting and F35 plunging. The 24 original paths keep their start points, end points, traversal order and handedness. Replacing short runs with chords through original vertices reduces cutting G1 blocks from 3,854 to 1,944. The maximum centerline change is 0.00142 mm. Linear chords avoid dependence on the controller's arc-tolerance setting around these lands.

**07** uses F100 cutting, F60 along the 7.9 mm entry ramp, and F18 for vertical tab transitions. The ramp alternates direction in the same slot. Completing the ramp span at each depth preserves the cut while eliminating the return to its starting end. Tool-center bounds remain X1.6–36.4 and Y1.6–29.4. Tabs span X10–14 and X24–28 on both horizontal edges, with the original Z−1.00 tab floor.

## Offline comparison and scrap acceptance

An independent pass over the written programs compared G3 arc centers and radii, finishing arcs, minimum depths, all isolation paths, and the union of level outline segments at each pass and tab height. It also checked ramp endpoints and stepdown, XY travel heights, spindle and dwell commands, modal setup, and final retract. The compensation, registration fixture and orientation match the original SMA-wide jobs. No machine was commanded.

1. Keep the partially completed PCB registered. Record the active work offset and fixture orientation. Use a separate scrap fixture or independent work offset with identical laminate, backing and clamping. Keep the actual PCB out of the scrap tool envelope. If you cannot protect its registration, defer scrap cutting until you can. Preview each file in Candle.
2. With dust extraction and eye protection, test 03 on scrap at 60% feed override first. Override reduces feed but leaves helix pitch unchanged. Then test a fresh coupon at 100%, including both bore sizes. Inspect for packed flutes, chipped edges, copper lifting and spindle slowdown. Check finished bores with measured pins or component leads and inspect the narrow DIP lands. Stop on chatter or poor fit.
3. Test 06 at 60% and then on fresh copper at 100%. Check both the high and low spots of the coupon, particularly the DIP and SMA isolation. Under magnification look for burrs and broken lands. Use a meter to verify open circuits across cuts and continuity within retained copper.
4. Test 07 on a supported coupon. Confirm clean slots, all four intact tabs, a 34 × 27 mm released outline and full breakthrough outside the tabs. If a faster job fails its scrap check, use the original file for that operation on the real board. Re-establish the real PCB's saved work offset, confirm alignment with the spindle stopped, and touch off Z for the installed cutter before resuming at 03.
