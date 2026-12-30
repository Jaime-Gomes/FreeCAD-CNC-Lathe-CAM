# FreeCAD CNC Lathe CAM

Phase 1 of an incremental FreeCAD add-on for conventional two-axis CNC lathes. This release adds persistent machine and cylindrical or tubular stock setup inside FreeCAD's CAM workbench. It does not generate turning toolpaths yet.

## Download and install

Download `FreeCAD_CNC_Lathe_CAM_Phase1_0.1.0.zip` from the [latest release](https://github.com/Jaime-Gomes/FreeCAD-CNC-Lathe-CAM/releases/latest). Extract it. Copy the extracted add-on contents (`Init.py`, `InitGui.py`, `package.xml`, and the `CNC_Lathe_CAM` folder) into your FreeCAD user `Mod/CNC_Lathe_CAM` folder, then restart FreeCAD and select the CAM workbench.

The full source code, tests, and documentation are included in the ZIP archive.

## Phase 1 features

- Machine Setup and Stock Setup commands in the native CAM menu and toolbar.
- Persistent, editable machine and stock objects in FreeCAD documents.
- Native CAM Job lathe type and stock link interoperability.
- Solid or hollow stock aligned with machine Z.
- Automatic enclosing stock estimate from a selected model's bounding box.
- Reusable machine profiles in validated JSON.
- FreeCAD-runtime tests for geometry, validation, job links, and save/reopen persistence.

## Compatibility

Developed and tested with the installed FreeCAD 26.3 environment. See the included `docs` folder for installation, technical architecture, user, and developer documentation.

## License

LGPL-2.1-or-later. See `LICENSE`.
