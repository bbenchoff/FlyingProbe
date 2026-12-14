# Buy list

Parts for the frame and the two gantries. Motors, V-wheels, the 2020 gantry extrusions, X belts and control boards come from the two donor Ender 3 printers and are not listed here.

Quantities marked *est.* are worked out from the CAD pictures and the plate drawings. Check them against the model.

## Frame

| Item | Needed | Source | Used for |
|---|---|---|---|
| 2040 V-slot extrusion, 500 mm | 4 | [SeekLiny 2040 V-slot, 4-pack, 500 mm, black (Amazon)](https://www.amazon.com/dp/B0D4CP2N52) or [OpenBuilds V-Slot 20x40, 500 mm](https://openbuildspartstore.com/v-slot-20x40-linear-rail/) | The four rails between the side panels. It must be V-slot, not plain T-slot, because the gantry wheels run on it. On the Amazon listing pick the 4-pack / 500 mm / black option. The end holes need tapping M5. |

## Y drive: belts, pulleys and idlers

Each gantry is driven at both ends, so there are four Y belts, four motors and four motor brackets. Every bracket carries a motor pulley for its own belt and an idler for the belt coming from the opposite panel.

<img src="Pics/MotorBracket.png" width="320">

| Item | Pack | Needed | Source | Used for |
|---|---|---|---|---|
| GT2 belt kit: 5 m of 6 mm belt, 4 × 20-tooth 5 mm bore pulleys, 4 idlers, 8 springs, 4 clamp blocks (Zeelo) | 1 kit | 4 pulleys, about 4.4 m of belt *est.* | [Amazon B08SMFM3Z6](https://www.amazon.com/dp/B08SMFM3Z6) | Y belts and Y motor pulleys |
| GT2 6 mm belt clamps, copper crimp (Yeebyee) | 20 | 8 *est.* | [Amazon B0BKQDRS14](https://www.amazon.com/dp/B0BKQDRS14) | Belt ends at the gantry plates |
| F688ZZ flanged ball bearing, 8 × 16 × 5 mm (uxcell) | 10 | 8 *est.* | [Amazon B07Z3F68H4](https://www.amazon.com/dp/B07Z3F68H4) | Y belt idlers, two per idler with the flanges outward |
| M8 × 1.25 × 30 mm button head screw, 18-8 stainless | 10 | 4 | [McMaster 92095A290](https://www.mcmaster.com/92095A290/), $9.65 | Idler axle |
| M8 × 1.25 thin nylon-insert locknut, zinc-plated | 5 | 4 | [McMaster 90453A115](https://www.mcmaster.com/90453A115/), $2.93 | Idler axle |
| 5/16" SAE washer, 17-7 PH stainless, 0.343" ID, 0.688" OD | 2 × 5 | 8 *est.* | [McMaster 90472A120](https://www.mcmaster.com/90472A120/), $16.84 | Either side of each idler |

## Probe heads and limit switches

| Item | Pack | Needed | Source | Used for |
|---|---|---|---|---|
| NEMA17 pancake linear stepper with 52 mm Tr5×8 lead screw shaft, RobotDigg 17HS0403-52N58 | 1 | 2 | [RobotDigg](https://robotdigg.com/product/1803/NEMA17-22mm-linear-stepper-motor-with-52mm-Tr5*8-lead-screw) | Z motor, one per probe head |
| LM4UU linear ball bearing, 4 mm bore (HiPicco) | 12 | 4 *est.* | [Amazon B0BR295RBN](https://www.amazon.com/dp/B0BR295RBN) | Guide rod in each probe head |
| Mechanical endstop switch module with cable (REIFENG) | 6 | 6 *est.* | [Amazon B07TWKH7F7](https://www.amazon.com/dp/B07TWKH7F7) | X, Y and Z on each gantry |

## Screws

Counts read from the holes in the plate drawings. Lengths are not confirmed.

| Item | Needed | Used for |
|---|---|---|
| M5 socket head, about 16 mm | 16 | Side panels into the tapped ends of the four rails (8 holes per panel) |
| M3 socket head | 16 | Four per Y motor through the motor bracket |
| M3 socket head | 8 | Four per X motor through the gantry motor plate |
| M3 socket head | 8 | Two per foot through the side panel |
| Bracket-to-panel screws | 16 | Four per motor bracket (8 holes of 4.2 mm per panel; M4 clearance or M5 tapped) |
| M5 screws, nuts and eccentric spacers for the V-wheels | from the donor printers | Gantry end plates and carriages |

## Made parts

Cut plates and printed parts are in [`Parts`](Parts) and listed in the [README](README.md#parts). The side panels are 6.35 mm (1/4") thick in the model.
