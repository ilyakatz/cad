# Recreated sofa armrest tray

Open **../SofaTray.FCStd** in FreeCAD. Expand **17 separate interlocking slats**
in the left model tree to select, measure, hide, or move each slat independently.
The supplied source files in `../../` were preserved.

The default reconstruction is **275.9 × 156 × 10 mm**, with **17 separate
solids**. Each slat was rebuilt from analytical line/arc section extrusions,
using the user's STEP as dimensional evidence. The default shapes match the
source after a translation to put the bottom-left extent at the origin.

This is a macro-parameterized reconstruction. It does **not** recover the
creator's original sketches, constraints, feature history, or motion assembly.
The connector profiles are preserved rather than replaced by generic pin hinges.

## Change the design

1. Open `SofaTray.FCStd` and double-click **Parameters** in the left tree.
2. Edit the green cells B2–B5:

   | Control | Default | Supported range / effect |
   | --- | --- | --- |
   | SlatCount | 17 | 2–17 slats |
   | SlatWidth | 16 mm | At least 16 mm; widens the central flat area, preserving connector arcs |
   | ConnectorRepeats | 6 | 1–12; tray depth is this number × 26 mm |
   | ExtraGap | 0 mm | 0–0.1 mm additional separation per joint; fit must be tested |

3. Click away from the edited cell to commit it.
4. Execute `RecreateTray.FCMacro` through **Macro → Macros**. Set the macro
   folder to this `rebuild` folder if the macro is not listed.

**Editing the spreadsheet alone does not rebuild the model. Rerun the macro.**
The macro updates the existing slat objects in `SofaTray.FCStd`. This keeps
their external assembly links intact for slats that remain in the design.
It also writes `SofaTray.step`, `JointTest.FCStd`, and `JointTest.step` in
the parent `recreated` folder. Save a copy elsewhere before making variants
you want to retain. Keep `profiles.json` beside the macro.

Thickness stays at 10 mm to preserve the reference connector geometry. For
reduced slat counts, outboard protrusions are trimmed but unused exterior
recesses remain. The alternating source connector phases are preserved.

## Print a test first

`JointTest.FCStd` and `JointTest.step` contain a new two-slat, 52 mm deep test
derived from the recreated tray. This is distinct from the original
`../../test-piece.stl`, which remains untouched.

Print the test at **100% scale**, flat with its bottom at Z=0. The creator's
documented starting point is a 0.4 mm nozzle, 0.2 mm layers, inner walls before
outer walls, and FormFutura EasyFil PET. Preview the joint gaps in the slicer;
avoid adding support that fills moving clearances. The default minimum
geometric gap is approximately 0.20 mm. Printer fit and physical movement are
not validated by CAD checks. Do not assume a safe load rating or sofa fit.

No STL was generated. Export selected slats as STL from the FreeCAD GUI if
your slicer does not accept STEP, keeping all parts in their original placement.

## Verification

- All 17 tray objects and both test objects reopen as valid single solids.
- Boolean comparison against every source slat gave less than 0.01 mm³
  difference per slat (the configured comparison tolerance).
- All adjacent tray slats have positive separation, approximately 0.20 mm
  minimum. No adjacent slats are fused.
- An alternate setting of 5 slats, 18 mm slat width, 2 repeats, and 0.05 mm
  extra gap also produced separate valid solids, with 0.25 mm minimum clearance.
- These checks establish static geometry correctness, not connector motion,
  retention, printability on a particular machine, or load capacity.

Optional preview images and STEP exports were removed during cleanup. Running the macro recreates the STEP exports.

## Source attribution

Derived from **Flexible Sofa Armrest Tray**, by **Airton Zanon**:
https://www.printables.com/model/1464695-flexible-sofa-armrest-tray

The source is licensed **Creative Commons Attribution–NonCommercial–ShareAlike
4.0**: https://creativecommons.org/licenses/by-nc-sa/4.0/

This derivative reconstruction retains that license. Changes: analytical
section reconstruction, origin normalization, separate named FreeCAD solids,
parameter-driven macro regeneration, adjustable dimensions, a cropped two-slat
test, and previews. No endorsement by the original creator is implied.


## Tray assembly and armrest preview

Run `CreateSofaTrayAssembly.FCMacro` in FreeCAD to build
`../SofaTrayAssembly.FCStd` from `../SofaTray.FCStd`. It creates 16 revolute
joints with the center slat grounded. Activate **Full tray assembly** to
explore the joints manually. Use **Snapshots → Flat starting pose** to reset.

Run `CreateSofaArmrestPreview.FCMacro` to build `../SofaArmrestPreview.FCStd`
using the joints and starting pose in `../SofaTrayAssembly.FCStd`. It uses the measured 230 mm maximum
armrest width and estimated shoulder and overall dimensions. Use
**Snapshots → Draped starting pose** to reset the preview. The saved pose
has 1.4 mm minimum clearance between the tray and armrest. Free dragging
uses approximate pivot axes and can allow solids to overlap.

Both assemblies store external links to the actual slats in `../SofaTray.FCStd`.
Keep all three files together when moving the project. Geometry updates in
the source slats flow to both assemblies on recompute. Each assembly has
its own joints and pose. If a design change moves hinge locations or
changes the slat count, review or rebuild the joint setup.

The assembly macros preserve existing outputs by default. Move an existing
output aside before rebuilding it.
