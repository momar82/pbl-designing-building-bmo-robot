# Lesson 5: Front Key Glue Pockets & Back-Side Screen/Pi Holder Frame

> **Duration:** `40 Minutes` • **Workspace:** `Part Studio 2` • **Standards:** NGSS MS-ETS1-4 (Functional Prototyping) • ISTE 1.4d
> **Navigation:** [← Lesson 4](lesson-04-front-plate-base.md) | [Course Hub](../README.md) | [Lesson 6 →](lesson-06-classic-back-cover.md) | [Interactive Web Lesson](https://momar82.github.io/pbl-designing-building-bmo-robot/#lesson-5)

Upgrade both sides of the flat Front Plate: carve shallow 1.2 mm recessed glue pockets on the front for all 7 decorative keys, then flip to the back side to add the 86.5 x 61.5 x 5 mm MPI3508/Pi holder frame with a 26 mm HDMI bridge gap!

---

## 40-Minute 5E STEM Pacing Guide

| Time | 5E Phase | Classroom Activity |
| :--- | :--- | :--- |
| **0:00 – 0:05 (5 min)** | **Engage** | View the Target Output (back side of Front Plate): see how working on a flat plate makes adding the screen frame super easy! |
| **0:05 – 0:11 (6 min)** | **Explain** | Tool Spotlight: Inscribed Polygon (triangle), Shallow Pocket Remove (1.2 mm), and Back-Face Flip Modeling. |
| **0:11 – 0:34 (23 min)** | **Elaborate** | Sketch & cut 7 front key pockets (1.2 mm), flip plate to Bottom view, sketch & add the 86.5x61.5x5 mm screen frame with 26 mm HDMI gap. |
| **0:34 – 0:40 (6 min)** | **Evaluate** | Verify key pockets do not pierce through the 3.5 mm plate and confirm the 26 mm bottom HDMI gap is open. |

---

## Tool Spotlight — Onshape Tools Taught in This Lesson

| Onshape Tool | Where to Find / Shortcut | Main Function in 3D CAD | How We Use It on BMO |
| :--- | :--- | :--- | :--- |
| **Inscribed Polygon** | `Sketch Toolbar Polygon` | Draws regular triangles, pentagons, or hexagons from a single center point and circle diameter. | Draws BMO's iconic 3-sided cyan triangle button pocket cleanly in two clicks. |
| **Shallow Pocket Cut** | `Extrude -> Remove (1.2 mm)` | Carves a shallow recess into a face without cutting all the way through the wall. | Creates exact glue alignment pockets for all 7 decorative buttons while leaving 2.3 mm solid backing. |
| **Flip-Side Modeling** | `View Cube 'Bottom'` | Turns a flat part over so you can sketch and add features directly onto its rear face. | Lets the 5 mm tall screen/Pi holder frame grow straight up off the flat Front Plate with zero supports! |

---

## Target Output Preview (What You Are Designing First!)

![Lesson 5 Target Output](../images/l5_04_back_screen_frame_output.png)
*Lesson 5 Target Output — Back side of the Front Plate featuring the 86.5 x 61.5 x 5 mm screen/Pi holder frame with a 26 mm bottom HDMI U-connector gap!*

---

## Step-by-Step Build Instructions

### Group A — Front Recessed Key Glue Pockets (1.2 mm Deep)

#### Step 5.1 — Sketch All 7 Key Alignment Outlines (+1 mm Clearance)

![Step 5.1: Sketch All 7 Key Alignment Outlines (+1 mm Clearance)](../images/l5_01_front_key_pockets_sketch.png)

**How to do it:**
1. Click Top on the View Cube (F). Start Sketch 2 on the flat front face of the Front Plate.
2. Draw all 7 button pocket outlines sized +1 mm larger than the printed buttons: Top dot (Ø 9.5), D-Pad (27x9 & 9x27), 2x Pills (16x6), 3-sided Triangle (Ø 9), Green circle (Ø 12.5), and Red circle (Ø 20).
3. Click Green Checkmark (✓).

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **D-Pad Pocket (+)** | `27 x 9 mm & 9 x 27 mm` | Fits 26 x 8 mm Yellow D-Pad (+1 mm slip fit) |
| **2x Pill Pockets / Top Dot** | `16 x 6 mm / Ø 9.5 mm` | Fits 15 x 5 mm pills & Ø 8.5 mm blue top dot |
| **Triangle / Green / Red** | `3x Ø 9 / Ø 12.5 / Ø 20 mm` | Fits cyan triangle, green Ø 11.5, and red Ø 19 buttons |

#### Step 5.2 — Carve Shallow 1.2 mm Glue Pockets (Extrude -> Remove)

![Step 5.2: Carve Shallow 1.2 mm Glue Pockets (Extrude -> Remove)](../images/l5_02_front_key_pockets_extrude.png)

**How to do it:**
1. Click Extrude (Shift+E), switch to the REMOVE tab, and select Sketch 2.
2. Set Depth = 1.2 mm (leaves 2.3 mm solid plastic behind every pocket!) and click ✓.

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Extrude Mode** | `Remove (Blind)` | Shallow glue guides—does NOT punch through front wall |
| **Pocket Depth** | `1.2 mm` | Deep enough to lock buttons straight during gluing |

### Group B — Flip Plate & Add Inside Screen/Pi Holder Frame (5 mm)

#### Step 5.3 — Sketch 86.5 x 61.5 mm Screen Frame + 26 mm HDMI Gap & Extrude Add 5 mm

![Step 5.3: Sketch 86.5 x 61.5 mm Screen Frame + 26 mm HDMI Gap & Extrude Add 5 mm](../images/l5_03_back_screen_frame_sketch.png)

**How to do it:**
1. Click Bottom on the View Cube (F) to view the flat back face of the Front Plate. Start Sketch 3 on that back face.
2. Centered around the 75 x 50 mm screen window, draw Inner 86.5 x 61.5 mm and Outer 94.5 x 69.5 mm rectangles, plus a 26 x 8 mm bottom-center rectangle for the HDMI U-connector gap. Click ✓.
3. Click Extrude (Shift+E) -> ADD -> select the U-shaped frame border (leaving center & 26 mm bottom gap open!) -> Depth = 5.0 mm -> click ✓!

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Inner Frame Pocket** | `86.5 x 61.5 mm` | Clears MPI3508 PCB (85.51 x 56.0 mm) + all 4 blue tabs (60.60 mm)! |
| **Outer Frame Size** | `94.5 x 69.5 mm` | Strong 4.0 mm retaining wall all around display |
| **Bottom HDMI Gap** | `26.0 mm wide open notch` | Lets the rigid HDMI U-connector pass straight through |
| **Frame Height** | `Add 5.0 mm` | Prints straight UP off flat Front Plate with zero supports! |

---

## Lesson 5 Exit Check

- [ ] All 7 front key pockets are recessed 1.2 mm cleanly on the outer front face.
- [ ] The back-side screen holder frame measures 86.5 x 61.5 mm inner and 5.0 mm tall.
- [ ] The 26 mm bottom HDMI U-connector gap is completely open.

---
**Continue:** [← Lesson 4](lesson-04-front-plate-base.md) | [Course Hub](../README.md) | [Lesson 6 →](lesson-06-classic-back-cover.md)
