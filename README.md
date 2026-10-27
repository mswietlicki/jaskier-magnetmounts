# BR-20/15 electromagnet mounts for campervan cabinets

Three parametric OpenSCAD designs for the 12 V [BR-20/15 holding electromagnet](#electromagnet)
(20 mm diameter, 15 mm long, M3 thread in the back, lead exiting from the side).
Open a `.scad` file in OpenSCAD and use the Customizer panel to tweak sizes.
Each design also has a [no power version](#no-power-version-static-magnet) for a
20 x 3 mm static disc magnet with an M3 hole: same wall mounting, no wiring.

| Corner mount (doors) | Low profile corner mount (doors) | Flat drawer mount (drawers) |
|---|---|---|
| ![Corner mount with ghost magnet](preview_corner_mount.png) | ![Low profile corner mount with ghost magnet](preview_corner_mount_lowprofile.png) | ![Flat drawer mount with ghost magnet](preview_drawer_mount.png) |

Renders use `part = "model"` and `show_magnet = true`: the translucent cylinder
is the magnet and the red rod is its lead.

| File | Use | Footprint (defaults) |
|---|---|---|
| `corner_mount.scad` | Cabinet doors: sits in the inside corner between side panel and shelf/top, side flanges | 40.6 x 40.6 mm, 18 mm deep |
| `corner_mount_lowprofile.scad` | Cabinet doors: same corner position, minimal front, screwed via tabs behind the magnet | 25.6 x 25.6 mm front, 48 mm deep incl. tabs |
| `drawer_mount.scad` | Drawers: screws flat onto the cabinet side panel, nothing taller than the magnet | 30 mm wide, 20 mm tall, 49 mm deep |

Ready-to-print STLs: `corner_mount.stl`, `corner_mount_lowprofile.stl`,
`drawer_mount_left.stl`, `drawer_mount_right.stl`, and the no power versions
`corner_mount_static.stl`, `corner_mount_lowprofile_static.stl`,
`drawer_mount_static_left.stl`, `drawer_mount_static_right.stl`.

## Electromagnet

The designs are sized for the BR-20/15 energise-to-hold electromagnet with an
M3 rear thread. Product page with specs:
[DomoticX: Elektromagneet 12V 2.5KG 20x15mm BR-20/15, M3](https://domoticx.net/webshop/elektromagneet-12v-25kg-20x15mm-hoog-br-2015-bevestiging-m3/).

| Spec | Value |
|---|---|
| Voltage | 12 V DC |
| Power | 2 W (200-250 mA) |
| Holding force | 2.5 kg |
| Body | 20 mm diameter, 15 mm high |
| Lead | 200 mm |
| Mounting | M3 threaded hole in the back |

The same magnet is also sold with an
[M4 thread](https://domoticx.net/webshop/elektromagneet-12v-25kg-20x15mm-hoog-br-2015-bevestiging-m4/).
That one fits the same pocket. Set `rear_screw_d = 4.5` and use an M4 screw.
The generic version of this part is often listed as P20/15. Check the diameter,
height and thread size before you buy.

## Corner mount

* Pocket holds the magnet with 0.3 mm radial clearance; the magnet face sits
  1 mm proud of the mount so the door (or its striker plate) always hits steel first.
* The magnet is fixed from behind with an M3 screw through the back plate
  (screw length = 4 mm back plate + thread depth in the magnet, typically M3x8).
* The cable slot points into the corner. The lead bends 90 degrees in the slot
  and runs along the corner through the back of the mount towards the rear of
  the cabinet, where you route it to the switch/relay.
* Two flanges with countersunk holes for 3.5-4 mm wood screws: one lies on the
  shelf, one against the side panel. Both screws are driven from the front.
* The part is symmetric about its diagonal, so the same print fits all four
  corners of a door opening.

## Low profile corner mount

![Low profile corner mount, rear: two tabs with the lead running along the corner between them](preview_corner_mount_lowprofile_rear.png)

* Same pocket, rear M3 screw and 45 degree cable slot as the corner mount,
  but the front is only a 2.5 mm shell around the magnet: a 25.6 mm square
  with one rounded corner. No side flanges.
* Two 4 mm tabs run 30 mm along the wall and along the shelf behind the back
  plate, each with two countersunk holes for 3 mm wood screws. From the
  front they are completely hidden behind the body.
* The tabs stop 4 mm short of the corner, so the lead comes out of the slot,
  bends backwards and runs along the open corner between the two tabs.
  `wall_t` sets the distance magnet to panel and therefore the bend radius
  (2.5 mm gives about 5.6 mm, raise it if the heat shrink is stiff).
* Also symmetric about its diagonal: one print fits all four corners.

## Flat drawer mount

![Flat drawer mount, wall side: the lead runs in the groove of the mounting tab](preview_drawer_mount_wall_side.png)

* All material stays inside the 20 mm vertical envelope of the magnet, so it
  fits where there is no height to spare (drawer slide above, drawer side below).
* The magnet is held by two side cradles (wall side and drawer side), a back
  plate with the M3 rear screw, and a 30 mm mounting tab that runs along the
  cabinet side panel behind the magnet.
* The lead exits towards the wall into a 4 mm channel cut through the wall-side
  cradle, bends backwards in the 7 mm gap between magnet and wall, passes a notch
  in the back plate and runs in a 3 mm deep groove on the wall side of the tab.
  Nothing of the cable is exposed on the drawer side.
* Two countersunk holes for 3 mm wood screws, staggered above and below the
  cable groove.
* Default is for the LEFT cabinet wall (wall on the left of the magnet when
  viewed from the front, as in the photo). Set `mirror_for_right_wall = true`
  for the right-hand wall.

## Assembly

1. Rotate the magnet so the lead points to the slot/channel, bend the lead
   90 degrees backwards about 6 mm from the body.
2. Slide the magnet into the mount from the front with the lead trailing in
   the slot, then fix it with the M3 screw from behind.
3. Screw the mount to the cabinet. Check the magnet face is flush with or a
   little in front of the door/drawer front contact face.
4. Fit the steel striker plate on the door or drawer so it lands flat on the
   magnet face. Any air gap costs most of the holding force.

## No power version (static magnet)

| Corner mount | Low profile corner mount | Flat drawer mount |
|---|---|---|
| ![Static corner mount with ghost disc magnet, screw and nut](preview_corner_mount_static.png) | ![Static low profile corner mount with ghost disc magnet, screw and nut](preview_corner_mount_lowprofile_static.png) | ![Static flat drawer mount with ghost disc magnet, screw and nut](preview_drawer_mount_static.png) |
| ![Static corner mount, back: hex pocket for the M3 nut](preview_corner_mount_static_rear.png) | ![Static low profile corner mount, back: hex pocket between the tabs](preview_corner_mount_lowprofile_static_rear.png) | ![Static flat drawer mount, back: hex pocket next to the tab](preview_drawer_mount_static_rear.png) |

Set `magnet = "static"` in any of the three files to build it for a
20 x 3 mm neodymium disc with an M3 countersunk hole in the middle instead of
the electromagnet. There is no wiring or switch: the door or drawer is held
whenever it touches the magnet. The STLs above are this setting with all
other parameters at their defaults.

* The outline, flanges, tabs and wood screw holes are the same as in the
  electromagnet version, and the disc face sits in the same place (1 mm proud
  of the mount front). A static mount fits the screw holes of an
  electromagnet mount and uses the same striker plate.
* The disc sits in a 2 mm deep recess. An M3 countersunk screw goes through
  the disc and the body into an M3 nut in a hex pocket that opens at the back.
* The room the 15 mm electromagnet used is now solid, and there is no cable
  slot, channel or groove. On the drawer mount the two cradles and the back
  plate become one block.
* Default screw is an M3x12 countersunk (ISO 10642 / DIN 7991). Its tip ends
  0.5 mm past the nut. Any length from 8 to 18 mm fits: set `disc_screw_len`
  and the nut pocket moves with it. Outside that range OpenSCAD stops with an
  error.
* Get the countersunk kind of disc. The screw head has to end flush with or
  below the magnet face, or it holds the striker plate off the magnet.

Assembly:

1. Push an M3 nut into the hex pocket from the back with a small screwdriver
   until it stops. The pocket is snug, so the nut stays in.
2. Put the disc in the recess, countersink facing out, and screw it to the
   nut. Stop when it is snug: neodymium discs crack if you overtighten them.
3. Screw the mount to the cabinet and fit the striker plate as for the
   electromagnet version.

## Printing

* `part = "print"` (default) already lays each part in its print orientation:
  corner mount on its back face, drawer mount on its flat side. No supports.
* The low profile corner mount prints on its front face with the tabs up.
  The pocket bottom is then a 20.6 mm bridge: fine for PETG with cooling,
  otherwise enable supports for that one surface only.
* PETG or ABS/ASA recommended (the van gets hot, PLA creeps). 5 perimeters,
  0.2 mm layers (see the PrusaSlicer profile below).
* All inner corners that carry load are rounded with `fillet_r` (flanges to
  body, tabs to back plate, the two low profile tabs to each other, drawer
  cradles to back plate). They add no overhangs in the orientations above.
  Printed front face down, only the drawer cradle fillets overhang, and they
  sit under the pocket roof that needs support anyway.
* `fit` controls the pocket clearance: 0.3 mm is a light press fit on most
  printers, raise it to 0.4 if the magnet will not slide in.
* The static versions print in the same orientations. The low profile one
  then bridges the 20.6 mm recess floor 2 mm above the bed instead of the
  pocket bottom. On the drawer mount the hex pocket runs sideways with a flat
  side on top, a 3.3 mm bridge.

## PrusaSlicer profile (Prusa CORE One / One+, 0.4 HF nozzle, PETG)

[`prusaslicer/magnet_mounts_COREONE_HF04_PETG.ini`](prusaslicer/magnet_mounts_COREONE_HF04_PETG.ini)
is a config bundle built on the Prusa system profiles (version 2.5.11). Import it with
**File > Import > Import Config Bundle**. It adds and selects:

* print `0.20mm STRUCTURAL Magnet mounts @COREONE HF0.4`
* filament `Prusament PETG Magnet mounts @COREONE HF0.4`, plus
  `Generic PETG Magnet mounts @COREONE HF0.4` for other PETG brands

Each preset inherits from the Prusa preset of the same kind, so PrusaSlicer marks
the changed values. To make the changes by hand instead, start from these presets:

| Where | Setting | Prusa preset | Mounts |
|---|---|---|---|
| Print, based on `0.25mm STRUCTURAL @COREONE HF0.4` | Layer height | 0.25 | 0.2 |
| | Perimeters | 2 | 5 |
| | Solid layers top / bottom | 4 / 3 | 5 / 4 |
| | Fill density, pattern | 15 % grid | 50 % gyroid |
| | Solid infill threshold area | 0 | 15 mm² |
| | Supports | for support enforcers only | support on build plate only |
| | Top contact Z distance | 0.25 | 0.2 |
| | Brim width | 0 | 3 mm |
| Filament, based on `Prusament PETG @COREONE HF0.4` | Nozzle temperature, other layers | 255 °C | 260 °C (Generic PETG: 250 → 255) |
| | Fan speed min / max | 30 / 60 % | 15 / 35 % |

Everything else stays as Prusa set it, including the slower STRUCTURAL
perimeter speeds (better layer bonding), 0.2 mm elephant foot compensation
(keeps the pocket entry from closing up when printing front face down),
"Don't support bridges" off (the pocket bottom gets supported), and the
60 % bridge fan.

## Key parameters

| Parameter | Default | Meaning |
|---|---|---|
| `magnet` | "electro" | "static" builds the no power version for a disc magnet |
| `magnet_d`, `magnet_h` | 20, 15 | magnet body |
| `disc_d`, `disc_t` | 20, 3 | static disc magnet |
| `disc_screw_len` | 12 | M3 countersunk screw length, sets how deep the nut sits |
| `nut_fit` | 0.2 | clearance of the hex nut pocket |
| `fit` | 0.3 | radial clearance of the pocket / disc recess |
| `rear_screw_d` | 3.4 | rear screw through hole (4.5 for the M4 magnet), also the static screw hole |
| `face_protrusion` | 1 | magnet face sticks out past the mount front |
| `cable_d` | 4 | slot / channel / groove width for the lead + heat shrink |
| `wall_gap` (drawer) | 7 | bend room between magnet and wall |
| `flange_len` (corner) | 14 | flange length past the body |
| `tab_len` (drawer, low profile) | 30 | mounting tab length behind the magnet |
| `wall_t` (low profile) | 2.5 | shell to the panels, sets the cable bend room |
| `fillet_r` | 3 | radius of the rounded inner corners where flanges/tabs meet the body (0 = sharp) |
