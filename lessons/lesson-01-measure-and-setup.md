# Lesson 1: Measuring Real Hardware, Tolerances & Onshape Setup

> **Duration:** `40 Minutes` • **Workspace:** `Setup & Workspace` • **Standards:** NGSS MS-ETS1-1 (Define Criteria & Constraints) • ISTE 1.4a
> **Navigation:** [Course Hub](../README.md) | [Course Hub](../README.md) | [Lesson 2 →](lesson-02-center-body-m3.md) | [Interactive Web Lesson](https://momar82.github.io/pbl-designing-building-bmo-robot/#lesson-1)

Before clicking a single 3D CAD button, engineers measure real electronics in millimeters, read official datasheets, apply 3D-printing clearance (+1 to +2 mm), and configure a millimeter workspace in Onshape.

---

## 40-Minute 5E STEM Pacing Guide

| Time | 5E Phase | Classroom Activity |
| :--- | :--- | :--- |
| **0:00 – 0:06 (6 min)** | **Engage** | Explore our 3-part M3 screw BMO architecture (Front Plate + Center Body + Back Cover) and see why the speakerphone faces backward. |
| **0:06 – 0:18 (12 min)** | **Explore** | Measure real parts using a ruler/digital caliper and read the official LCDWIKI MPI3508 blueprint + Kaysuda SP100U specs. |
| **0:18 – 0:24 (6 min)** | **Explain** | Learn the Golden Rule of 3D Printing (Clearance/Tolerance) and explore Onshape's document setup & View Cube navigation. |
| **0:24 – 0:35 (11 min)** | **Elaborate** | Create your Onshape document 'BMO Robot v1.6' and lock Workspace Units to Millimeter (mm). |
| **0:35 – 0:40 (5 min)** | **Evaluate** | Complete the measurement conversion check and verify millimeter units are active. |

---

## Tool Spotlight — Onshape Tools Taught in This Lesson

| Onshape Tool | Where to Find / Shortcut | Main Function in 3D CAD | How We Use It on BMO |
| :--- | :--- | :--- | :--- |
| **Create -> Document** | `Top-left blue button` | Creates a new cloud-saved 3D CAD project container holding multiple Part Studios and Assemblies. | Holds all 5 Part Studios of our BMO Robot v1.6 inside one organized project. |
| **Workspace Units** | `Document Menu (☰)` | Sets the measurement system (Millimeter, Inch, Degree) for every sketch and extrude. | Locks our entire BMO project to Millimeter (mm) so every 3D-printed part matches our real electronics. |
| **View Cube & Fit (F)** | `Top-right cube / Key F` | Rotates the 3D camera (Front, Top, Right, Isometric Shift+7) and centers your model on screen. | Lets you inspect inside, back, and side walls smoothly while designing. |

---

## Target Output Preview (What You Are Designing First!)

![Lesson 1 Target Output](../images/00_three_part_m3_architecture.png)
*Target Course Architecture: 3-Part M3 Screw Body (3.5 mm Front + 51 mm Center + 3.5 mm Back = 58 mm Slim Depth), Rear-Facing Vertical SP100U Speakerphone, and Peg-Mounted Sitting Limbs.*

### Real Hardware Reference Photos & Official Datasheet

| Digital Caliper (mm) | Raspberry Pi 3 (`85 x 56 mm`) | MPI3508 3.5" Display | Kaysuda SP100U (`Ø 80 x 32 mm`) |
| :---: | :---: | :---: | :---: |
| ![Digital Caliper](../images/ref_digital_caliper.jpg) | ![Raspberry Pi 3](../images/ref_raspberry_pi_3.png) | ![MPI3508 Display](../images/ref_mpi3508_display.jpg) | ![Kaysuda SP100U](../images/ref_kaysuda_sp100u.jpg) |
| *[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Digital_caliper.jpg)* | *[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Raspberry_Pi_3_(24651527564).png)* | *Official Product Photo* | *Portable USB Conference Speakerphone* |

![Official LCDWIKI MPI3508 Mechanical Blueprint](../images/ref_mpi3508_blueprint.png)
*Official MPI3508 Mechanical Drawing — Source: [LCD-Wiki 3.5inch HDMI Display-B](http://www.lcdwiki.com/3.5inch_HDMI_Display-B). Notice the `56.0 mm` PCB width vs. `60.60 mm` outer width including the 4 blue tabs!*

---

## Step-by-Step Build Instructions

### Group A — Hardware Measurements & Clearance Sheet

#### Step 1.1 — Read Real Hardware Dimensions & Apply Clearance

![Step 1.1: Read Real Hardware Dimensions & Apply Clearance](../images/00_measuring_hardware_guide.png)

**How to do it:**
1. Always measure physical electronics in millimeters (mm) using a digital caliper (zeroed at 0.00 mm) or millimeter ruler.
2. Read the official MPI3508 blueprint carefully: the main PCB is 85.51 x 56.0 mm, while the 4 blue side tabs extend the outer width to 60.60 mm!
3. Add +1.0 to +2.0 mm of 3D-printing clearance to every opening and holder so plastic shrinkage never blocks your hardware.

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Raspberry Pi 3 PCB** | `85.0 x 56.0 mm` | Standard board footprint (~17 mm tall with USB/LAN ports) |
| **MPI3508 Display Body** | `85.51 x 56.0 mm (60.60 mm w/ tabs)` | Active viewing screen (AA) is 73.44 x 48.96 mm -> Cutout 75 x 50 mm |
| **Kaysuda SP100U** | `Ø 80.0 x 32.0 mm` | Stands vertically facing BACK -> Cradle slot 82 x 34 mm (+2 mm) |
| **M3 Fasteners (8x)** | `Ø 3.4 mm clear / Ø 2.8 mm pilot` | Covers get clearance holes; Center Body gets tight pilot holes |

### Group B — Create Your Onshape Document & Lock Millimeters

#### Step 1.2 — Create a New Onshape Document

![Step 1.2: Create a New Onshape Document](../images/l1_01_create_doc.png)

**How to do it:**
1. Open cad.onshape.com and sign in with your own student account.
2. Click the blue Create button in the top-left corner.
3. Click Document..., type 'BMO Robot v1.6', and click Create.

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Document Name** | `BMO Robot v1.6` | Main cloud project holding all 5 Part Studios |
| **Starting Tab** | `Part Studio 1` | Where we build the open-tube Center Body in Lessons 2–3 |

#### Step 1.3 — Set Workspace Units to Millimeter (mm)

![Step 1.3: Set Workspace Units to Millimeter (mm)](../images/l1_02_units_mm.png)

**How to do it:**
1. Click the top-left document menu (☰) beside the Onshape logo and select Workspace units...
2. Change Length default unit to Millimeter.
3. Click the Green Checkmark (✓) to save.

**Parameters to Edit / Enter:**

| Parameter | Value | Purpose |
| :--- | :--- | :--- |
| **Length Default Unit** | `Millimeter` | Matches digital calipers, datasheets, and 3D slicers |
| **Angle Default Unit** | `Degree` | Standard angles for tilted arms and fillets |

---

## Lesson 1 Exit Check

- [ ] I can explain why 3D-printed holes need +1 to +2 mm of clearance.
- [ ] I know why the MPI3508 inside holder uses 61.5 mm height (clears the 60.60 mm blue tabs).
- [ ] My Onshape document 'BMO Robot v1.6' is created and set to Millimeter (mm).

---
**Continue:** [Course Hub](../README.md) | [Course Hub](../README.md) | [Lesson 2 →](lesson-02-center-body-m3.md)
