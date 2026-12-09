# MC SMA inverter · 34 × 27 mm

**Already completed 01 and 02?** [Resume with the faster 03, 06 and 07 files](candle/fast/README.md). Run 03 with the corn mill, flip once, run 06 with the V-bit, then finish with 07 and the corn mill.

[KiCad board](MC-SMA.kicad_pcb) · [Component render](assembled.jpg) · [Full-size SMA fit check](fit-check.svg) · [Candle jobs](candle/)

J1 is the input next to R1. J2 is the output. Install both SMA center contacts on the solder side, with the threaded ends facing outwards. Solder both pairs of shell tabs to the ground copper. Install short solid wire through W1, W2 and W3, solder each on both faces and trim flush before fitting the jacks. Both shields and OP177 pin 3 share ground. J5 takes +15 V and J6 takes −15 V. The supply midpoint must already share the signal ground externally for this two-wire rail connection. Use a high-impedance scope input.

## Check the actual jacks

The photos show edge-launch jacks. KiCad's Amphenol 132289 footprint and STEP model serve as the mechanical reference. Print the fit check at actual size and measure its 20 mm bar. Seat one loose jack on a scrap edge of the same thickness. Check the center pin and both ground fingers against the print on the signal face, the two fingers on the reverse, and clearance around the flush W2 stitch. Nominal center-contact to shell-finger spacing is 4.25 mm, finger to finger 8.50 mm. If the pattern misses, measure the spacing, reach and board slot before cutting. [Reference drawing](https://www.mouser.com/datasheet/2/18/1/amphs06501_1-2259276.pdf)

## Milling margin

The routed input and output are 2.00 mm wide, SUM is 1.80 mm, and the rails are 2.00 and 2.40 mm. The DIP lands are 2.80 × 1.95 mm with a 0.95 mm hole and 0.50 mm minimum nominal annulus. The unavoidable adjacent DIP land gap is 0.59 mm. The two 3.60 mm square rail pads have 1.30 mm bores. Both faces retain broad common-ground copper. MC is 0.80 mm stroke.

Candle traces each isolation contour twice, 0.15 and 0.28 mm outside the protected copper, at Z−0.22 mm. Copper left between the grooves and pads increases the effective land. With a true 30° included angle, 0.10 mm tip and local surface error within ±0.10 mm, penetration is 0.12–0.32 mm and ideal groove width is 0.164–0.271 mm. This budget assumes ordinary 35 µm copper, secure flat mounting and negligible runout. With the spindle off, touch off or use a dial indicator at the corners, middle and both SMA positions on **each face**. Keep all readings within ±0.10 mm of the chosen zero. Refixture or surface the spoilboard if outside that range. Scrap-test on identical stock at both height extremes. Inspect continuous grooves, continuity along a test track, and open circuit across its isolation.

## Candle order

Use 1.6 mm stock, sacrificial backing and the existing lower-left fixture XY zero. A 38 × 36 mm machining area plus clamp clearance is required. Keep XY fixed. Touch off Z on the copper after each tool change and flip.

1. Solder copper up. Run **01** with a measured 0.80 mm cutting-diameter corn mill. Registration centers are X5 Y33 and X33 Y33, depth 4 mm.
2. Swap to the 30° × 0.10 mm V-bit. Run **02** for solder-side traces, launches and MC.
3. Swap to the 0.80 mm corn mill. Run **03** for all 17 holes. Depth is 2 mm.
4. Stop the spindle. Flip left-to-right about X19, seat on the two 1/8-inch shanks, reclamp and remove the pins. With spindle off and tip above copper, verify the J5 hole at X27 Y25, J6 at X17 Y6, and W1 at X10 Y6. Stop if the center misses by more than 0.20 mm.
5. Swap to the V-bit. Recheck the surface and zero Z. Run **06** on the component face.
6. Swap back to the 0.80 mm corn mill and run **07** for the tabbed outline to Z−2 mm. Deburr both SMA edges and check for copper smeared between signal and shield.

## Verification before power

KiCad reports zero unrouted connections. A planar simulation of both CAM faces at groove widths 0.154 and 0.280 mm checked the bottom signal and rail connections, separation of unlike nets, and ground regions reachable from the three stitches. This is a geometric check. A physical test cut and connector fit check remain necessary. KiCad flags the ten intentional copper-to-edge SMA pads and the W2 hole within the J1 courtyard. W2 sits between the reference fingers and needs a flush solder joint. Other findings cover library and silkscreen metadata. The CAM retains extra blank copper outside protected features, so the preview and milled copper boundaries differ.

Before installing U1, verify continuity from each SMA shell to pin 3 and to the other shell. Check J1 center to R1, J2 center to pin 6, J5 to pin 7 and J6 to pin 4. Check for shorts between each center and its shell, and between both rails and ground. With power off and resistors installed, expect resistance through the signal network.
