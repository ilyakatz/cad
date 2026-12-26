---
name: freecad-design
description: Create, revise, validate, and export parametric mechanical designs with FreeCAD Python macros and native .FCStd documents. Use for new FreeCAD parts or assemblies, photo- or drawing-based reconstruction, manufacturable injection-molded or machined solids, STEP/STL exports, geometry corrections, and validation of FreeCAD shape integrity.
---

# FreeCAD Design

Create reproducible CAD from a parameterized Python macro. Treat photographs as shape references, not dimensional evidence.

## FreeCAD 2.x Environment

**Critical: FreeCAD 2.x (conda build) has a heavily stripped headless Python API.**

- **Headless Python API WORKS for**: `Part.makeBox()`, `Part.makeCylinder()`, `.cut()`, `.fuse()`, `.removeSplitter()`, `doc.addObject("Part::Feature", name)`, `doc.saveAs()`, `Part.export()`. All topology operations are available.
- **Headless Python API DOES NOT WORK for**: `doc.newView()`, `doc.ActiveView`, `view.saveImage()`, `FreeCADGui`, all visualization (`OCC.Core.OpenGl`, `OCC.Core.Visualisation`). These are compiled out of the headless build.
- **FreeCAD CLI binary has NO headless mode**: Running `FreeCAD <script.py>` crashes on exit regardless of content. Always use Python directly with the correct paths.

Locate the installed bundle first: this machine has used both `FreeCAD.app` and `FreeCAD 2.app`. Do not assume the app name identifies its version. For the conda bundle, use its bundled Python with these paths (replace the bundle name as needed):
```
Python:     /Applications/FreeCAD 2.app/Contents/Resources/bin/python
PYTHONPATH: /Applications/FreeCAD 2.app/Contents/Resources/lib
PYTHONHOME: /Applications/FreeCAD 2.app/Contents/Resources
PATH:       /Applications/FreeCAD 2.app/Contents/Resources/libexec
            /Applications/FreeCAD 2.app/Contents/Resources/bin
DYLD_LIBRARY_PATH: /Applications/FreeCAD 2.app/Contents/Resources/lib
```

## Workflow

1. Inspect the project and reference inputs. Preserve existing user files and unrelated edits.
2. Establish part boundaries, axes, origin, units, manufacturing process, material, fits, and critical dimensions. If the user permits assumptions, record them explicitly and expose them as named parameters.
3. Locate FreeCAD Python (not the CLI binary) at `/Applications/FreeCAD 2.app/Contents/Resources`. Set `PYTHONPATH` and `DYLD_LIBRARY_PATH` as above. **Do not use `FreeCAD <script.py>` CLI invocation** — it crashes.
4. Create a `.FCMacro` as the source of truth. Use millimetres, named parameters, deterministic object names, and one final `PartDesign::Feature` or `Part::Feature` per requested solid.
5. Keep components separate. Fuse geometry that belongs to one manufactured part; never use visual color as a substitute for correct solid ownership.
6. Add a parameter spreadsheet and design-notes object to the document. State assumed materials, tolerances, clearances, attachment details, and omitted hidden features.
7. Build geometry headlessly via Python's `Part` module and save `.FCStd`. Export STEP when requested or needed for the user's downstream workflow (`Part.export()` works). Do NOT attempt STL meshing in the affected headless build — `BRepMesh_FastDiscreteExplorer` was removed and `MeshPart` API changed.
8. Run `scripts/validate_fcstd.py` with FreeCAD's Python executable (headless). Correct every failure before delivery.
9. If the user needs a visual, generate an SVG from the Python geometry using an isometric projection renderer (see `/freecad-generate-image` skill). Do not attempt FreeCAD GUI rendering headlessly.
10. Clean up generated working files and organize the deliverables as below. Lead with a clickable native model link; link optional exports or rebuild sources only when useful. Summarize dimensional assumptions and the scope of validation concisely.

## Deliverables and cleanup

- Keep the output folder minimal by default: finished `.FCStd` models at the top level, and the macro plus required data together in a single `rebuild/` subfolder. Preserve user-provided downloads and unrelated files.
- Logs, extraction scripts, one-off checks, intermediate SVGs, and redundant exports are working artifacts, not default deliverables. Remove generated temporary artifacts after successful verification; retain evidence only when needed to explain a failure or explicitly requested.
- Do not retain both STEP and FCStd, or both SVG and PNG, merely because they were generated. Keep the formats the user needs. Preview images may be shown from a separate preview location without cluttering the model folder.
- Rebuild sources are reusable, not temporary. Keep required companion data with the macro. After moving files, update relative paths and instructions, and verify parameter loading from a reopened model. Separate the macro's data directory from its output directory when they differ.
- A small print-test model is useful for uncertain moving clearances or fits; do not generate one for every design. Name and explain it plainly: a small sample to check that joints move or parts fit before spending filament on the full model.

## Imported and articulated models

- One imported tree item can contain many disconnected solids or mesh components. Inspect actual solids/components before describing a model as one physical piece. Prefer STEP over STL for solid measurements and geometry edits; STEP does not normally recover the creator's original sketches or feature history.
- For reconstruction, use the supplied CAD geometry as dimensional evidence. Preserve interlocking connector profiles and separate part ownership. A curved interlocking connector is not necessarily a common-axis pin hinge.
- Check minimum surface separation between neighboring moving parts as well as solid validity. Bounding-box overlap alone does not establish a collision. State which geometric comparisons were performed and their tolerances.
- For geometry made from repeated extruded sections, analytical line/arc profiles can reproduce a supplied STEP without importing the whole solid as an opaque feature. Verify the reconstructed result against the source; do not claim to have recovered its original design history.
- Distinguish static CAD validation from demonstrated motion, retention, printer fit, and load capacity. Recommend a small print test where appropriate. Preserve attribution and source-license details in the model notes when making a derivative.

## Modeling rules

- Prefer robust primitives, extrusions, revolutions, and conservative booleans over fragile topological edge references.
- Call `removeSplitter()` after completed boolean chains when appropriate.
- Extend cutting tools beyond the target in both directions to avoid coincident-face failures.
- Do not claim spreadsheet-driven behavior unless expressions or a persistent proxy actually drive recomputation. A macro parameter table is parameterized regeneration, not live spreadsheet parametrics.
- Model nominal geometry. Apply resin shrink at tooling/export stage unless the user requests shrink-scaled parts.
- Add draft only when the pull direction and tooling intent are known or explicitly assumed.
- Use general tolerances only for non-mating features. Specify functional clearances separately.
- Avoid threads, knurling, and dense cosmetic detail unless required; represent them with manufacturable simplified geometry.

## Headless API notes

- **Shape validation**: Use `obj.Shape.isValid()` (on the Feature's Shape property), NOT `solid.IsValid()` (TopoDS_Solid has no Python-exposed IsValid in FreeCAD 2.x).
- **STL export headless**: Not possible in FreeCAD 2.x. `BRepMesh_FastDiscreteExplorer` was removed, and `MeshPart` API signature changed. Export STEP or save FCStd and let the user mesh in the GUI if needed.
- **SVG rendering workaround**: For visual output, use a Python isometric projection renderer (see `/freecad-generate-image`). This is the recommended approach for delivering images without the GUI.
- **Solid count check**: `obj.Shape.Solids` returns a list of TopoDS_Solid objects. Check `len(obj.Shape.Solids) == 1` instead of `isValid()`.
- **Import order in the observed conda build**: Import `FreeCAD` before `Part` and before helper imports used by the script; initialization was observed to remove earlier bindings, and importing `Part` first crashed. Keep this workaround scoped to the affected build.
- **Document lookup and regeneration**: Check `name in App.listDocuments()` before `App.getDocument(name)`, which raises for a missing document. Reopening an FCStd can change its internal document name; identify a generated model by its expected objects/marker, not only its original name. Test reading edited parameter cells after reopening without overwriting the delivered defaults.

## Photo reconstruction

- Use at least two views before inferring depth or feature ownership.
- Use color, occlusion, tangent continuity, and silhouette changes together when separating parts.
- Never derive precise scale from an uncalibrated photograph.
- When the user asks for best judgment, choose coherent nominal dimensions and list them in the macro rather than pausing.
- After a user identifies a mismatch, revise the underlying solid ownership or profile instead of applying a cosmetic patch.

## Validation

Run:

```bash
<freecad-python> scripts/validate_fcstd.py path/to/model.FCStd ObjectNameA ObjectNameB
```

The validator opens the saved document, recomputes it, and checks that named objects exist, have valid non-null shapes, and each contain exactly one solid.

For injection-molded or machined production reviews, read [references/manufacturing-checks.md](references/manufacturing-checks.md).
