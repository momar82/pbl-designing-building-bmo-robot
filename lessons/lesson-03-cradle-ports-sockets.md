# Lesson 3: Vertical Speaker Cradle, Pi Ports, Recessed BMO & Peg Sockets

> **Duration:** `40 Minutes` • **Workspace:** `Part Studio 1` • **Standards:** NGSS MS-ETS1-2 (Evaluate Solutions) • ISTE 1.4d
> **Navigation:** [← Lesson 2](lesson-02-center-body-m3.md) | [Course Hub](../README.md) | [Lesson 4 →](lesson-04-front-plate-base.md) | [Interactive Web Lesson](https://momar82.github.io/pbl-designing-building-bmo-robot/#lesson-3)

Transform the empty Center Body into a functional robotics frame: add the vertical Kaysuda SP100U floor cradle, open the right-side Pi USB/LAN port, carve zero-support 1 mm recessed B M O pockets, and drill circular arm & leg peg sockets!

---

## 40-Minute 5E STEM Pacing Guide

| Time | 5E Phase | Classroom Activity |
| :--- | :--- | :--- |
| **0:00 – 0:05 (5 min)** | **Engage** | View the Target Output: notice how the round arm peg hole sits dead-center inside the 'O' of B M O! |
| **0:05 – 0:11 (6 min)** | **Explain** | Tool Spotlight: Sketching on Part Faces, Extrude ADD vs. REMOVE, and Sketch Text (A) for zero-support recessed pockets. |
| **0:11 – 0:34 (23 min)** | **Elaborate** | Add the 82x34 vertical SP100U cradle, 22x56 Pi port cutout, 1 mm recessed B M O pockets on both sides, and Ø 10.6 mm arm/leg sockets. |
| **0:34 – 0:40 (6 min)** | **Evaluate** | Inspect all 21 features for zero errors and verify peg socket clearances. |

---

## Tool Spotlight — Onshape Tools Taught in This Lesson

| Onshape Tool | Where to Find / Shortcut | Main Function in 3D CAD | How We Use It on BMO |
| :--- | :--- | :--- | :--- |
| **Extrude — ADD** | `Shift + E -> Add Tab` | Adds new 3D material and fuses it seamlessly into your existing part. | Builds the 14 mm tall vertical speakerphone slot cradle directly onto the inside floor. |
| **Extrude — REMOVE** | `Shift + E -> Remove Tab` | Cuts material away from a solid—either all the way through or to a shallow depth. | Cuts the Pi USB/LAN window, 1 mm recessed B M O pockets, and Ø 10.6 mm peg sockets. |
| **Sketch Text** | `Toolbar 'A' Icon` | Places customizable bold typography onto any flat sketch face. | Marks the exact B, M, O locations on both sides so flat black letters glue straight in! |

---

## Target Output Preview (What You Are Designing First!)

![Lesson 3 Target Output](../images/l3_05_peg_sockets_output.png)
*Lesson 3 Target Output — Complete Center Body with vertical SP100U cradle, right Pi USB/LAN window, 1 mm recessed B M O pockets, and Ø 10.6 mm arm & leg peg sockets!*

---

## Step-by-Step Build Instructions

### Group A — Vertical Kaysuda SP100U Bottom Slot Cradle

#### Step 3.1 — Sketch the Vertical Speakerphone Slot on the Inside Floor

![Step 3.1: Sketch the Vertical Speakerphone Slot on the Inside Floor](../images/l3_01_cradle_sketch.png)

**How to do it:**
1. Orbit to look down at the inside bottom floor of Part Studio 1. Click Sketch, click that flat inside floor, and press N then F.
2. Draw two centered rectangles (R) centered along the floor (25.5 mm from front/back): Inner 82 x 34 mm and Outer 88 x 40 mm.
3. Click Green Checkmark (✓) to finish Sketch 2.

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Inner Slot Size** | `82.0 x 34.0 mm` | Fits vertical Ø 80 x 32 mm SP100U with +2 mm clearance |
| **Outer Wall Size** | `88.0 x 40.0 mm` | Creates sturdy 3 mm cradle walls inside our 51 mm depth |
| **Speaker Direction** | `Perforated face -> BACK` | Points sound directly out our Back Cover 3x3 speaker grille |

#### Step 3.2 — Extrude the Vertical Speakerphone Cradle (Add 14 mm)

![Step 3.2: Extrude the Vertical Speakerphone Cradle (Add 14 mm)](../images/l3_02_cradle_extrude_14mm.png)

**How to do it:**
1. Orbit to an isometric angle looking inside the body. Click Extrude (Shift+E) and select the ADD tab.
2. Click ONLY the 3 mm rectangular ring strip between 82x34 and 88x40.
3. Set Depth = 14 mm pointing upward and click Green Checkmark (✓).

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Extrude Mode** | `Add (Merge with Part 1)` | Fuses cradle cleanly onto the floor |
| **Cradle Height** | `14.0 mm` | Holds the vertical speakerphone rock-solid upright |

### Group B — Right Pi Port Window, Recessed B M O Pockets & Peg Sockets

#### Step 3.3 — Cut the Right-Side Raspberry Pi USB & Ethernet Window

![Step 3.3: Cut the Right-Side Raspberry Pi USB & Ethernet Window](../images/l3_03_right_pi_port.png)

**How to do it:**
1. Click Right on the View Cube, start Sketch 3 on the flat Right outer wall.
2. Centered horizontally in the upper section (Z = 108 to 164 mm from bottom), draw a 22 x 56 mm rectangle and close Sketch 3.
3. Click Extrude (Shift+E) -> REMOVE -> Depth = 10 mm -> click Green Checkmark (✓).

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Port Window Size** | `22.0 x 56.0 mm` | Direct access to Pi 3's 4x USB-A & Ethernet ports |
| **Height Range** | `108 to 164 mm from bottom` | Aligned directly beside the inside screen/Pi holder |
| **Extrude Remove Depth** | `10.0 mm` | Cuts cleanly through the 3.5 mm wall |

#### Step 3.4 — Carve Shallow 1.0 mm B M O Glue Pockets & Arm/Leg Peg Sockets

![Step 3.4: Carve Shallow 1.0 mm B M O Glue Pockets & Arm/Leg Peg Sockets](../images/l3_04_side_bmo_pockets.png)

**How to do it:**
1. Right Wall (Sketch 4): Use Text (A) to stack bold B, M, O (~18 mm tall) below the Pi port -> Extrude REMOVE 1.0 mm.
2. Left Wall (Sketch 5): Use Text (A) to stack bold B, M, O (~22 mm tall) centered on the Left wall -> Extrude REMOVE 1.0 mm.
3. Peg Sockets (Sketches 6–8): Cut one Ø 10.6 mm hole inside the center of 'O' on BOTH sides (Remove 10 mm) for the arms, plus two Ø 10.6 mm holes on the bottom outer floor (±36 mm from center, 16 mm from front) for the sitting legs!

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **B M O Pocket Depth** | `Remove 1.0 mm (Both Sides)` | Zero overhangs! Shows exact spot to glue flat black letters |
| **Arm Peg Sockets (2x)** | `Ø 10.6 mm (inside Left & Right 'O')` | Fits 10 mm shoulder pegs cleanly with +0.6 mm clearance |
| **Leg Peg Sockets (2x)** | `Ø 10.6 mm (Bottom, ±36 mm, 16 mm front)` | Fits 10 mm upward hip pegs cleanly under BMO |

---

## Lesson 3 Exit Check

- [ ] Vertical 82 x 34 x 14 mm SP100U slot sits cleanly on the inside bottom floor.
- [ ] Right side has the 22 x 56 mm Pi port above the 1.0 mm recessed B M O pockets.
- [ ] Both side 'O' centers and both bottom leg spots have clean Ø 10.6 mm peg sockets.

---
**Continue:** [← Lesson 2](lesson-02-center-body-m3.md) | [Course Hub](../README.md) | [Lesson 4 →](lesson-04-front-plate-base.md)
