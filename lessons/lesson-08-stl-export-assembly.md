# Lesson 8: Final Design Review, Binary STL Export & M3 Screw + Glue Assembly

> **Duration:** `40 Minutes` • **Workspace:** `All 5 Part Studios` • **Standards:** NGSS MS-ETS1-2 & MS-ETS1-4 (Verification & Manufacturing) • ISTE 1.4d
> **Navigation:** [← Lesson 7](lesson-07-glue-keys-peg-limbs.md) | [Course Hub](../README.md) | [Course Hub](../README.md) | [Interactive Web Lesson](https://momar82.github.io/pbl-designing-building-bmo-robot/#lesson-8)

Perform a final engineering quality check across all 5 Part Studios, export watertight Binary STL files in millimeters, verify zero-support slicer orientations, and assemble your slim 3-part BMO robot with 8x M3 screws and glue!

---

## 40-Minute 5E STEM Pacing Guide

| Time | 5E Phase | Classroom Activity |
| :--- | :--- | :--- |
| **0:00 – 0:06 (6 min)** | **Engage** | Celebrate! Review all 5 Part Studios in your finished BMO Robot v1.6 document and check zero red errors. |
| **0:06 – 0:12 (6 min)** | **Explain** | Tool Spotlight: Binary STL Export (Millimeter Units) and Zero-Support 3D-Printing Orientation. |
| **0:12 – 0:28 (16 min)** | **Elaborate** | Export all 5 Part Studios as Binary STLs, verify bed placement in your slicer (OrcaSlicer/PrusaSlicer/Cura), and review the M3 screw + glue assembly sequence. |
| **0:28 – 0:40 (12 min)** | **Evaluate** | Complete the Master Engineering Verification Checklist and STEM Design Rubric reflection. |

---

## Tool Spotlight — Onshape Tools Taught in This Lesson

| Onshape Tool | Where to Find / Shortcut | Main Function in 3D CAD | How We Use It on BMO |
| :--- | :--- | :--- | :--- |
| **Export -> Binary STL** | `Right-click Part -> Export...` | Converts your parametric CAD solid into a 3D-printable triangle mesh (.stl) for slicers. | Exports all 5 Part Studios in exact Millimeter units so zero scaling is needed in OrcaSlicer. |
| **Zero-Support Orientation** | `3D Slicer 'Lay on Face'` | Places each part's largest flat surface onto the build plate so nothing prints in mid-air. | Guarantees crisp prints, zero support scars, and fast classroom print times! |

---

## Target Output Preview (What You Are Designing First!)

![Lesson 8 Target Output](../images/l8_02_complete_v16_assembly_guide.png)
*Lesson 8 Master Manufacturing & Assembly Guide — Zero-Support Bed Orientation, Glue & Peg Limbs, and 8x M3 Screw Enclosure Assembly!*

---

## Step-by-Step Build Instructions

### Group A — Export All 5 Part Studios as Binary STL (Millimeter)

#### Step 8.1 — Export Each Part Studio as Binary STL in Millimeters

![Step 8.1: Export Each Part Studio as Binary STL in Millimeters](../images/l8_01_export_stl.png)

**How to do it:**
1. Open Part Studio 1, right-click Part 1 in the bottom-left Parts list, and click Export...
2. Set Format = STL, STL Format = Binary, Units = Millimeter, Resolution = Medium (or Fine), and click Export.
3. Repeat for Part Studio 2 (Front Plate), Part Studio 3 (Back Cover), Part Studio 4 (Keys & B M O — print 2 sets of B M O in black!), and Part Studio 5 (4 Sitting Limbs).

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Format / STL Format** | `STL / Binary` | Compact, fast-loading industry standard for all 3D slicers |
| **Export Units** | `Millimeter` | CRITICAL! Wrong units (inch/meter) will make BMO tiny or giant |
| **Recommended Slicer** | `0.20 mm layer • 3 walls • 15% gyroid • Supports OFF` | Every single v1.6 part prints cleanly with ZERO supports! |
| **Assembly Hardware** | `8x M3 x 10 mm screws + CA/craft glue` | 4x M3 for Front Plate + 4x M3 for Back Cover |

---

## Lesson 8 Exit Check

- [ ] All 5 Part Studios exported as Binary STL in Millimeter units with zero errors.
- [ ] Every part lies flat on its zero-support face inside my 3D slicer.
- [ ] I know the exact assembly order: glue keys/letters -> peg limbs -> mount MPI3508+Pi on Front Plate -> 4x M3 Front -> drop vertical SP100U facing BACK -> 4x M3 Back Cover!

---
**Continue:** [← Lesson 7](lesson-07-glue-keys-peg-limbs.md) | [Course Hub](../README.md) | [Course Hub](../README.md)
