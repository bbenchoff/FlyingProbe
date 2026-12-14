# FlyingProbe

[![Two probe heads stepping across a bare PCB](Pics/Renders/flying_probe_preview.webp)](Pics/Renders/flying_probe_cine.mp4)

*Preview loop. Click it for the full 40 second render ([`flying_probe_cine.mp4`](Pics/Renders/flying_probe_cine.mp4), 20 MB). A longer 90 second cut is in [`flying_probe_long.mp4`](Pics/Renders/flying_probe_long.mp4) (1080p, 78 MB).*

A two-headed flying probe tester for bare and assembled PCBs, built from the parts of two Ender 3 printers.

A flying probe tester touches a pair of needles to any two points on a board and measures between them, so it can check a PCB for opens and shorts without a custom bed-of-nails fixture. This one puts two independent gantries over a fixed bed. Each gantry carries one probe head that moves in X along the gantry and in Z down to the board, and the gantries move in Y along a shared pair of rails.

![The machine frame with both gantries](Pics/ProbeMachineFull.png)

## Status

The current state of this repo is only the X and Y axes and motion platform; the Z axis -- the actual probe -- has not been built yet.

This repository holds the mechanical design for the frame and the two gantries: the cut plates, the printed parts and pictures of each. The probe heads in the video are not in the parts set yet, and there is no wiring or software here. Bought parts are listed in [`BOM.md`](BOM.md).

## How it goes together

The X carriage is mostly taken from an old-style Ender3 3D printer. Some parts are replaced, but the motors and belts are taken from a 3D printer. In addition, you will need to have parts manufactured from sheet stock (sendcutsend) or 3D printed. You will also need four (4) lengths of 2040 V-slot aluminum extrusion. _Some_ Ender3 printers came with a Z-axis extension, which used 500mm V-slot extrusion, or you could spend $50 [and buy some here](https://www.amazon.com/dp/B0FM7N2PZV?th=1).

Two side panels are tied together by aluminium extrusions, which are also the Y rails. Each gantry is one extrusion that rides those rails on V-wheels, with a motor plate at one end and an end plate at the other. A carriage runs along each gantry on its own V-wheels and is driven by a belt.

![One X gantry with its carriage](Pics/XCarriageFull.png)

## Parts

### Cut plates

Flat parts, as DXF outlines in [`Parts/DXF`](Parts/DXF).

| Part | Picture | File |
|---|---|---|
| Left side panel | <img src="Pics/LeftSidePanel.png" width="220"> | [`LeftSidePanel.dxf`](Parts/DXF/LeftSidePanel.dxf) |
| Right side panel | <img src="Pics/RightSidePanel.png" width="220"> | [`RightSidePanel.dxf`](Parts/DXF/RightSidePanel.dxf) |
| Gantry motor plate | <img src="Pics/MotorPlate.png" width="220"> | [`MotorPlate.dxf`](Parts/DXF/MotorPlate.dxf) |
| Gantry end plate | <img src="Pics/EndPlate.png" width="220"> | [`EndPlate.dxf`](Parts/DXF/EndPlate.dxf) |
| Gusset 1 | <img src="Pics/Gusset1.png" width="220"> | [`Gusset1.dxf`](Parts/DXF/Gusset1.dxf) |
| Gusset 2 | <img src="Pics/Gusset2.png" width="220"> | [`Gusset2.dxf`](Parts/DXF/Gusset2.dxf) |

### Printed parts

STL files in [`Parts/STL`](Parts/STL).

| Part | Picture | File |
|---|---|---|
| Motor bracket | <img src="Pics/MotorBracket.png" width="220"> | [`MotorBracket.stl`](Parts/STL/MotorBracket.stl) |
| Endstop holder | <img src="Pics/EndstopHolder.png" width="220"> | [`EndstopHolder.stl`](Parts/STL/EndstopHolder.stl) |
| X spacer, motor end | <img src="Pics/XspacerMotor.png" width="220"> | [`XSpacerMotor.stl`](Parts/STL/XSpacerMotor.stl) |
| X spacer, idler end | <img src="Pics/XSpacerEnd.png" width="220"> | [`XSpacerEnd.stl`](Parts/STL/XSpacerEnd.stl) |
| Z limit switch cover | <img src="Pics/ZLimitCover.png" width="220"> | [`Zlimitcover.stl`](Parts/STL/Zlimitcover.stl) |
| Foot | <img src="Pics/foot.png" width="220"> | [`Foot.stl`](Parts/STL/Foot.stl) |

## Repository layout

```
Parts/DXF      cut plate outlines
Parts/STL      printed parts
Pics           pictures of the machine and of each part
Pics/Renders   video renders and the preview loop above
```
