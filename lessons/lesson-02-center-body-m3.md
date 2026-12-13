# Lesson 2: Open Center Body Frame & 4 Continuous M3 Screw Posts

> **Duration:** `40 Minutes` • **Workspace:** `Part Studio 1` • **Standards:** NGSS MS-ETS1-4 (Develop 3D Model) • ISTE 1.4a
> **Navigation:** [← Lesson 1](lesson-01-measure-and-setup.md) | [Course Hub](../README.md) | [Lesson 3 →](lesson-03-cradle-ports-sockets.md) | [Interactive Web Lesson](https://momar82.github.io/pbl-designing-building-bmo-robot/#lesson-2)

Build the slim 51 mm deep open-tube Center Body with 4 continuous corner M3 screw bosses in a single clean Extrude—zero Shell errors and zero printing supports!

---

## 40-Minute 5E STEM Pacing Guide

| Time | 5E Phase | Classroom Activity |
| :--- | :--- | :--- |
| **0:00 – 0:05 (5 min)** | **Engage** | Inspect the Target Output: why does a 51 mm Center Body + 3.5 mm Front + 3.5 mm Back equal our exact 58 mm slim BMO? |
| **0:05 – 0:11 (6 min)** | **Explain** | Tool Spotlight: 2D Sketch, Center Point Rectangle (R), Circle (C), Dimension (D), Extrude (Shift+E), and Fillet (Shift+F). |
| **0:11 – 0:34 (23 min)** | **Elaborate** | Sketch the 136x180 outer & 129x173 inner walls, add 4 corner M3 bosses, Extrude 51 mm, and Fillet 7 mm outer corners. |
| **0:34 – 0:40 (6 min)** | **Evaluate** | Hide default planes (P), verify Parts (1) with 4 clean Ø 2.8 mm corner pilot holes, and complete the exit check. |

---

## Tool Spotlight — Onshape Tools Taught in This Lesson

| Onshape Tool | Where to Find / Shortcut | Main Function in 3D CAD | How We Use It on BMO |
| :--- | :--- | :--- | :--- |
| **Sketch + Center Point Rectangle** | `Toolbar Sketch / Key R` | Creates a 2D drawing on a flat plane and draws a rectangle perfectly centered on the Origin. | Draws both our 136x180 mm outer shell and 129x173 mm inner cutout symmetrically. |
| **Center Point Circle & Dimension** | `Key C / Key D` | Draws circles and locks every edge and diameter to exact millimeter values. | Places our 4 continuous Ø 11 mm corner screw bosses and Ø 2.8 mm M3 pilot holes. |
| **Extrude (New) & Fillet** | `Shift + E / Shift + F` | Pushes a 2D sketch into a 3D solid, then rounds sharp corners smoothly. | Extrudes the 51 mm open center frame in one step and rounds the 4 outer edges to 7 mm. |

---

## Target Output Preview (What You Are Designing First!)

![Lesson 2 Target Output](../images/l2_04_body_output.png)
*Lesson 2 Target Output — Slim 136 x 51 x 180 mm Open Center Body with 3.5 mm walls, 7 mm rounded corners, and 4 continuous M3 corner screw posts!*

---

## Step-by-Step Build Instructions

### Group A — Sketch the Hollow Wall Profile & 4 M3 Corner Posts

#### Step 2.1 — Sketch Outer (136 x 180 mm) & Inner (129 x 173 mm) Rectangles

![Step 2.1: Sketch Outer (136 x 180 mm) & Inner (129 x 173 mm) Rectangles](../images/l2_01_body_sketch_rects.png)

**How to do it:**
1. Click Sketch, choose the Front plane in the Features list, and press N (Normal view) then F (Fit).
2. Select Center point rectangle (R), click the Origin dot, drag out, and type 136 [Enter] then 180 [Enter].
3. Draw a second Center point rectangle (R) from the Origin: type 129 [Enter] then 173 [Enter] (leaving exact 3.5 mm walls!).

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Sketch Plane** | `Front Plane` | Lets the open tube extrude straight front-to-back |
| **Outer Width x Height** | `136 x 180 mm` | Matches Front Plate & Back Cover outer outline |
| **Inner Width x Height** | `129 x 173 mm` | Creates sturdy 3.5 mm walls all around |

#### Step 2.2 — Add 4 Continuous M3 Corner Screw Bosses Inside Sketch 1

![Step 2.2: Add 4 Continuous M3 Corner Screw Bosses Inside Sketch 1](../images/l2_02_body_sketch_m3_corners.png)

**How to do it:**
1. Still inside Sketch 1, select Center point circle (C).
2. Near each of the 4 inside corners, draw two concentric circles: Ø 11 mm outer boss and Ø 2.8 mm inner M3 pilot hole.
3. Use Dimension (D) to lock every corner circle center 8.5 mm from both nearest outer edges, then click Green Checkmark (✓).

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Corner Boss Outer Dia** | `Ø 11.0 mm` | Strong plastic ring tucked cleanly inside each corner |
| **M3 Pilot Hole Dia** | `Ø 2.8 mm` | Allows M3 screws to bite cleanly from BOTH front and back! |
| **Corner Inset (X & Y)** | `8.5 mm from outer edges` | Matches the exact 8.5 mm inset on Front Plate & Back Cover |

### Group B — Extrude 51 mm Deep & Add 7 mm Outer Corner Fillets

#### Step 2.3 — Extrude Center Body (51 mm) & Fillet Outer Edges (7 mm)

![Step 2.3: Extrude Center Body (51 mm) & Fillet Outer Edges (7 mm)](../images/l2_03_body_extrude_51mm.png)

**How to do it:**
1. Press Shift+7 (Isometric), click Extrude (Shift+E), and select ONLY the 3.5 mm wall border + 4 corner boss rings (leave the big center opening AND the 4 tiny Ø 2.8 mm holes open!).
2. Type Depth = 51 mm and click Green Checkmark (✓). Press P to hide default planes.
3. Click Fillet (Shift+F), set Radius = 7 mm, click all 4 long front-to-back outer corner edges, and click ✓!

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Extrude Mode / Depth** | `New / 51.0 mm` | 3.5 Front + 51.0 Center + 3.5 Back = 58.0 mm slim BMO |
| **Outer Edge Fillet** | `7.0 mm (4 outer edges)` | Smooth iconic BMO corners + leaves wide flat side walls |
| **Resulting Parts** | `Parts (1)` | Single unified solid open frame |

---

## Lesson 2 Exit Check

- [ ] My Center Body is 136 x 51 x 180 mm with 7 mm rounded outer corners.
- [ ] All 4 continuous corner posts have clean Ø 2.8 mm M3 pilot holes open from both front and back.
- [ ] Parts list shows exactly Parts (1) with zero red errors.

---
**Continue:** [← Lesson 1](lesson-01-measure-and-setup.md) | [Course Hub](../README.md) | [Lesson 3 →](lesson-03-cradle-ports-sockets.md)
