<p align="right">
  <strong>English</strong> |
  <a href="README.zh-CN.md">中文</a>
</p>

# PoseMatcher

![PoseMatcher UI](Images/PoseMatcher_Preview.png?v=20261202)

PoseMatcher is a Maya tool for **skeleton alignment**. It rotates a non-MetaHuman humanoid rig (DAZ, Mixamo, or your own custom character) so that its bone directions match the default MetaHuman rest pose, driven by a MetaHuman ↔ your model joint map. Once aligned, the pose can be exported as a BVH clip or as a DAZ Studio pose preset.

Tested with DAZ G2 / G3 / G8 / G8.1 / G9 and Mixamo models in Maya 2025.

![Alignment result](Images/PoseMatcher_Result.png)

## Features

| Feature | Description |
| --- | --- |
| **Skeleton alignment** | For each mapped joint, the parent bone is rotated so the child's direction matches its MetaHuman counterpart. Twist along the bone axis is preserved, and the whole alignment runs as a single undoable step. |
| **Joint mapping table** | Two synchronized lists (MetaHuman joints / your model joints). Add pairs by selection, remove them, auto-detect by base name, or add all finger chains in one click. |
| **Joint map presets** | Ready-made mapping JSONs for several generations under `JsonConfig/`. Load, save, and reset maps from the UI. |
| **Namespace detection** | Detects the DAZ namespace / prefix from the selected root joint, so namespaced imports work without manual editing. |
| **Pose mirror** | Mirror the DAZ skeleton's current pose across the YZ plane (X axis): copy every left joint's rotation onto its right counterpart, or the reverse. jointOrient / rotateAxis differences between the two sides are handled automatically and the result is re-ordered to the target joint's rotate order; center joints (spine, pelvis, head, …) are left untouched. |
| **Mesh utils** | Merge two selected meshes into one (deduplicating overlapping vertices, writing an OBJ plus a `*_MergeInfo.npz` with vertex colors), and restore them later from that info file. |
| **BVH export** | Export the current pose as a single-frame BVH. An optional reference BVH (e.g. one exported from DAZ Studio) is used as the hierarchy template — joint names, offsets and channel order — so the result stays compatible with the source tool. |
| **DUF export** | Export the current pose as a DAZ Studio pose preset (`.duf`, gzip-compressed JSON). Uses `name://@selection/` URLs, so the preset is figure-agnostic and applies to the selected figure in DAZ Studio. |

> For the DAZ Studio side (DazToMaya bridge install, the OBJ Export Options dialog used when exporting OBJ) see [DAZTools/README.md](DAZTools/README.md).

## Requirements

- Autodesk Maya (tested on Maya 2025, Python 3)
- `numpy` available in **mayapy**
- DAZ Studio only if you want to apply the exported `.duf` pose

Install numpy for Maya's Python:

```
"C:\Program Files\Autodesk\Maya2025\bin\mayapy.exe" -m pip install numpy
```

## Installation

Copy `PoseMatcher.py` into your Maya scripts folder (or anywhere on disk) and run it from the Script Editor as a Python script. The UI opens as **Skeleton Alignment Tool**.

## Usage

1. Import your character and the MetaHuman into the same scene. Import the character **with a namespace** (see [Notes](#notes)).
2. Run `PoseMatcher.py`.
3. Under **Skeleton Settings**, select the MetaHuman root joint and click **Get Selected**; repeat for your model's root joint. Click **Auto Detect** for the namespace if needed.
4. Under **File Settings**, browse to a mapping JSON in `JsonConfig/` that matches your character generation, then click **Load Map**. You can also build the table manually with **Add Selected** and **Add Fingers**, and save it with **Save Map**.
5. Click **ALIGN SKELETONS**. Check the Script Editor output — every aligned bone and any missing joints are reported there.
6. Optionally:
   - **Pose Mirror (DAZ)**: after aligning, pose just one side (e.g. the left arm) and click **Mirror Left → Right** (or the reverse) to copy it onto the other side; center joints stay untouched.
   - **BVH Export**: pick an output path; set **Reference BVH** to a BVH exported from DAZ Studio to keep the exact hierarchy, then click **Export DAZ Pose as BVH**.
   - **DUF Export**: pick an output `.duf` path and click **Export DAZ Pose as DUF** to get a pose preset usable in DAZ Studio.
   - **Mesh utils**: select two meshes and click **Merge to one mesh**; later select the merged mesh and the saved `*_MergeInfo.npz` and click **Restore to two meshes**.

## Joint map presets

Mapping files are simple dictionaries of `{"metahuman_joint": "your_model_joint"}`:

| File | Target rig |
| --- | --- |
| `JsonConfig/DAZ2_Metahuman.json` | DAZ Genesis 2 |
| `JsonConfig/DAZ3_Metahuman.json` | DAZ Genesis 3 |
| `JsonConfig/DAZ8_Metahuman.json` | DAZ Genesis 8 |
| `JsonConfig/DAZ81_Metahuman.json` | DAZ Genesis 8.1 |
| `JsonConfig/DAZ9_Metahuman.json` | DAZ Genesis 9 |
| `JsonConfig/Mixamo.json` | Mixamo characters |

These are starting points: edit the JSON or the table directly when your rig uses different bone names.

## Troubleshooting

- **`numpy not found`** — install numpy via `mayapy` as shown above.
- **`Wrong number or type of arguments for overloaded function 'new_MVector'`** — close the tool window and run the script again.
- **Nothing aligns / many joints reported as "not found"** — check that the namespace field is right, and that the mapping JSON matches your character generation.
- **Auto-detect produces a wrong table** — auto-detection matches bones purely by base name and is not reliable; prefer a preset JSON or a hand-built map.

## Notes

1. Always review the mapping JSON that pairs MetaHuman joints with your model's joints; mismatched names silently produce a wrong pose.
2. Do not simply drag an FBX into Maya. If the imported model is a mess, re-import with a namespace — `Windows → General Editors → Namespace Editor`:

   ![Import with prefix](Images/ImportWithPrefix.gif)

3. Alignment rotates bones only — it does not move, scale or skin anything.
4. The BVH export writes one frame of the current pose, not an animation clip.

## License

You may modify and distribute the code freely. For commercial use, please contact me first.
