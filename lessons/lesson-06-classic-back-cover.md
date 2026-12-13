# Lesson 6: Classic Flat Back Cover (Rear-Facing Speaker Vents & M3 Mount)

> **Duration:** `40 Minutes` • **Workspace:** `Part Studio 3` • **Standards:** NGSS MS-ETS1-2 (Acoustic & Thermal Design) • ISTE 1.4a
> **Navigation:** [← Lesson 5](lesson-05-front-keys-screen-frame.md) | [Course Hub](../README.md) | [Lesson 7 →](lesson-07-glue-keys-peg-limbs.md) | [Interactive Web Lesson](https://momar82.github.io/pbl-designing-building-bmo-robot/#lesson-6)

Design BMO's iconic flat Back Cover with 4 matching M3 clearance holes, 5 top cooling slots for the Raspberry Pi 3, a 3x3 grid of speaker/mic sound holes directly behind our rear-facing vertical SP100U, recessed battery-door styling, and a bottom power slot!

---

## 40-Minute 5E STEM Pacing Guide

| Time | 5E Phase | Classroom Activity |
| :--- | :--- | :--- |
| **0:00 – 0:05 (5 min)** | **Engage** | Inspect the Target Output: notice how the classic battery-door rectangle neatly frames the 3x3 speaker grille directly behind the backward-facing Kaysuda SP100U! |
| **0:05 – 0:11 (6 min)** | **Explain** | Tool Spotlight: Acoustic & Thermal Vent Placement, Grid Spacing, and Decorative Surface Detailing (1 mm Remove). |
| **0:11 – 0:34 (23 min)** | **Elaborate** | Sketch the 136 x 180 mm cover with M3 holes, 5 top slots, 3x3 speaker holes & bottom power slot; Extrude 3.5 mm, Fillet 7 mm, and carve the 1 mm battery-door groove. |
| **0:34 – 0:40 (6 min)** | **Evaluate** | Verify M3 hole alignment and confirm 100% flat zero-support printability. |

---

## Tool Spotlight — Onshape Tools Taught in This Lesson

| Onshape Tool | Where to Find / Shortcut | Main Function in 3D CAD | How We Use It on BMO |
| :--- | :--- | :--- | :--- |
| **Vent & Grille Layout** | `Rectangles & Circles with Spacing` | Arranges evenly spaced cooling slots and circular acoustic holes using Dimension (D). | Keeps the Raspberry Pi 3 cool (5 top slots) and projects clear voice audio from the rear-facing SP100U (3x3 holes). |
| **Surface Detail Groove** | `Sketch 2 -> Extrude Remove 1.0 mm` | Engraves crisp architectural panel lines onto a flat 3D-printed surface. | Adds BMO's classic back battery-door frame and 4 corner dots without any extra parts! |

---

## Target Output Preview (What You Are Designing First!)

![Lesson 6 Target Output](../images/l6_03_back_cover_detail_output.png)
*Lesson 6 Target Output — Classic Flat 136 x 180 x 3.5 mm Back Cover with 4 M3 holes, 5 cooling vents, recessed battery-door frame around 3x3 speaker holes, and bottom power slot!*

---

## Step-by-Step Build Instructions

### Group A — Sketch Back Cover, Vents & Rear-Facing Speaker Grille

#### Step 6.1 — Sketch Outer Plate, 4 M3 Holes, 5 Top Vents, 3x3 Speaker Holes & Power Slot

![Step 6.1: Sketch Outer Plate, 4 M3 Holes, 5 Top Vents, 3x3 Speaker Holes & Power Slot](../images/l6_01_back_cover_sketch.png)

**How to do it:**
1. Click '+' -> Create Part Studio (Part Studio 3). Start Sketch 1 on Top plane (N, F).
2. Draw an Origin-centered 136 x 180 mm rectangle + 4x Ø 3.4 mm M3 clearance holes at 8.5 mm corner inset.
3. Add 5 top vertical slots (6 x 44 mm, 18 mm spacing), a 3x3 grid of Ø 8 mm speaker/mic holes (15 mm spacing) in the middle-lower zone, and a 58 x 12 mm bottom power slot (14 mm from bottom). Click ✓.

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Cover Size / M3 Holes** | `136 x 180 mm / 4x Ø 3.4 mm (8.5 mm inset)` | Bolts straight onto Center Body's rear M3 posts |
| **5 Top Cooling Slots** | `6.0 x 44.0 mm (18 mm apart)` | Ventilates Raspberry Pi 3 CPU heat |
| **3x3 Speaker/Mic Grille** | `9x Ø 8.0 mm circles (15 mm grid)` | Aligned directly behind rear-facing vertical SP100U! |
| **Bottom Power Slot** | `58.0 x 12.0 mm (14 mm up)` | Classic bottom vent + Pi micro-USB power exit |

#### Step 6.2 — Extrude Back Cover (3.5 mm), Fillet 7 mm & Carve 1 mm Battery-Door Groove

![Step 6.2: Extrude Back Cover (3.5 mm), Fillet 7 mm & Carve 1 mm Battery-Door Groove](../images/l6_02_back_cover_extrude.png)

**How to do it:**
1. Click Extrude (Shift+E), select ONLY the flat outer cover face (leaving M3 holes, 5 vents, 9 speaker holes, and power slot open!), Depth = 3.5 mm -> click ✓. Press P to hide planes, then Fillet the 4 outer corners to 7 mm.
2. Start Sketch 2 on the outer face: draw a 78 x 54 mm outer / 74 x 50 mm inner rectangle framing the 3x3 speaker grille + 4 corner Ø 4 mm dots. Click ✓.
3. Click Extrude (Shift+E) -> REMOVE -> select the 2 mm border strip + 4 corner dots -> Depth = 1.0 mm -> click ✓!

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Cover Thickness / Fillet** | `3.5 mm / 7.0 mm corners` | Matches Front Plate & Center Body identically |
| **Battery-Door Groove** | `78 x 54 / 74 x 50 mm (Remove 1.0 mm)` | Crisp classic BMO detail + 4x Ø 4 mm corner dots |

---

## Lesson 6 Exit Check

- [ ] Back Cover has 4 matching Ø 3.4 mm M3 clearance holes at 8.5 mm corner inset.
- [ ] All 5 top cooling vents, 9 rear speaker holes, and the 58 x 12 mm bottom slot cut cleanly through.
- [ ] The 1.0 mm battery-door groove neatly frames the 3x3 speaker grille.

---
**Continue:** [← Lesson 5](lesson-05-front-keys-screen-frame.md) | [Course Hub](../README.md) | [Lesson 7 →](lesson-07-glue-keys-peg-limbs.md)
