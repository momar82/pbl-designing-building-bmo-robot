# Lesson 4: Flat Front Plate — Outer Shape, M3 Clearance Holes & Screen Cutout

> **Duration:** `40 Minutes` • **Workspace:** `Part Studio 2` • **Standards:** NGSS MS-ETS1-1 (Fastener Fit) • ISTE 1.4a
> **Navigation:** [← Lesson 3](lesson-03-cradle-ports-sockets.md) | [Course Hub](../README.md) | [Lesson 5 →](lesson-05-front-keys-screen-frame.md) | [Interactive Web Lesson](https://momar82.github.io/pbl-designing-building-bmo-robot/#lesson-4)

Create a brand-new Part Studio for BMO's flat, bolt-on Front Plate—matching our Center Body's 136 x 180 mm outline and 8.5 mm corner M3 holes, with crisp openings for the MPI3508 display and front floppy vent.

---

## 40-Minute 5E STEM Pacing Guide

| Time | 5E Phase | Classroom Activity |
| :--- | :--- | :--- |
| **0:00 – 0:05 (5 min)** | **Engage** | View the Target Output: why does a separate flat Front Plate make mounting the screen and reprinting mistakes 10x easier? |
| **0:05 – 0:11 (6 min)** | **Explain** | Tool Spotlight: Creating a New Part Studio (+) and Clearance Holes (Ø 3.4 mm) vs. Pilot Holes (Ø 2.8 mm) for M3 screws. |
| **0:11 – 0:34 (23 min)** | **Elaborate** | Sketch the 136 x 180 mm Front Plate with 4 M3 holes, 75 x 50 mm screen window, and 46 x 5 mm floppy slot; Extrude 3.5 mm and Fillet 7 mm. |
| **0:34 – 0:40 (6 min)** | **Evaluate** | Double-check that all 4 M3 holes match the exact 8.5 mm corner inset of Part Studio 1. |

---

## Tool Spotlight — Onshape Tools Taught in This Lesson

| Onshape Tool | Where to Find / Shortcut | Main Function in 3D CAD | How We Use It on BMO |
| :--- | :--- | :--- | :--- |
| **Create Part Studio (+)** | `Bottom-left '+' Tab Button` | Starts a clean independent modeling tab inside the same Onshape document. | Keeps the Front Plate completely separate from the Center Body for flat 3D printing. |
| **Clearance Hole (Ø 3.4 mm)** | `Circle Tool (C) + Dimension (D)` | A hole slightly wider than an M3 screw (3.0 mm) so the screw slides smoothly through the cover. | Lets 4x M3 screws pass through the Front Plate and tighten securely into the Ø 2.8 mm Center Body corners. |

---

## Target Output Preview (What You Are Designing First!)

![Lesson 4 Target Output](../images/l4_03_front_cutouts_output.png)
*Lesson 4 Target Output — Flat 136 x 180 x 3.5 mm Front Plate with 7 mm rounded corners, 4 matching Ø 3.4 mm M3 clearance holes, 75 x 50 mm screen window, and 46 x 5 mm floppy slot!*

---

## Step-by-Step Build Instructions

### Group A — Sketch the Flat Front Plate & Openings

#### Step 4.1 — Sketch Outer 136 x 180 Plate, 4 M3 Holes, Screen Window & Floppy Slot

![Step 4.1: Sketch Outer 136 x 180 Plate, 4 M3 Holes, Screen Window & Floppy Slot](../images/l4_01_front_sketch_m3.png)

**How to do it:**
1. Click '+' (bottom-left) -> Create Part Studio (Part Studio 2). Start Sketch 1 on the Top plane (N, F).
2. Draw an Origin-centered 136 x 180 mm rectangle and place 4x Ø 3.4 mm circles at 8.5 mm from every outer corner edge.
3. Draw the centered 75 x 50 mm screen window (bottom edge 112 mm from plate bottom) and 46 x 5 mm floppy slot (~14 mm below screen), then click ✓.

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Plate Outer Size** | `136.0 x 180.0 mm` | Matches Center Body outer outline identically |
| **4x M3 Clearance Holes** | `Ø 3.4 mm (8.5 mm corner inset)` | Lines up 100% with Center Body Ø 2.8 mm M3 posts |
| **Screen Cutout** | `75.0 x 50.0 mm (112 mm up)` | Frames MPI3508 active screen (73.44 x 48.96 mm) + clearance |
| **Floppy Vent Slot** | `46.0 x 5.0 mm` | Iconic BMO slot + front airflow vent |

#### Step 4.2 — Extrude Front Plate (3.5 mm) & Fillet 4 Corners (7 mm)

![Step 4.2: Extrude Front Plate (3.5 mm) & Fillet 4 Corners (7 mm)](../images/l4_02_front_extrude_3_5mm.png)

**How to do it:**
1. Press Shift+7, click Extrude (Shift+E), and select ONLY the flat plate face (leaving all 4 M3 holes, screen window, and floppy slot open!).
2. Set Depth = 3.5 mm and click Green Checkmark (✓). Press P to hide default planes.
3. Click Fillet (Shift+F), set Radius = 7 mm, select the 4 vertical corner edges of the plate, and click ✓!

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Front Plate Thickness** | `3.5 mm` | Sturdy flat front face; prints with zero supports |
| **Corner Fillet Radius** | `7.0 mm` | Matches Center Body corners seamlessly |

---

## Lesson 4 Exit Check

- [ ] Part Studio 2 contains a flat 136 x 180 x 3.5 mm plate with 7 mm rounded corners.
- [ ] All 4 M3 clearance holes are Ø 3.4 mm centered 8.5 mm from outer edges.
- [ ] The 75 x 50 mm screen window sits 112 mm above the bottom edge.

---
**Continue:** [← Lesson 3](lesson-03-cradle-ports-sockets.md) | [Course Hub](../README.md) | [Lesson 5 →](lesson-05-front-keys-screen-frame.md)
