# Project-Based Learning: Designing and Building BMO Robot

## Part 1: Beginner 3D CAD Design in Onshape (45-Minute STEM Lesson)

> **Live Web Lesson:** Once GitHub Pages is enabled, open this interactive student guide directly in your browser at:
> `https://momar82.github.io/pbl-designing-building-bmo-robot/`

Welcome to **Part 1** of our Project-Based Learning series: **Designing and Building a BMO Robot**!
In this hands-on, **45-minute beginner 3D CAD lesson** (100% 3D design in **Onshape**—no programming required), you will measure real electronic parts, apply engineering tolerances, design a simple hollow 3D-printable BMO robot shell and back cover, design **separate decorative front buttons to glue on after printing**, and export print-ready `.stl` files.

---

## STEM Lesson Overview & Standards Alignment

| Lesson Element | Details |
| :--- | :--- |
| **Instructional Model** | **5E STEM Inquiry & Engineering Design** (Engage, Explore, Explain, Elaborate, Evaluate) |
| **Lesson Duration** | **45 Minutes** |
| **Tools Required** | Computer with web browser + free **Onshape** account (`cad.onshape.com`), ruler or digital caliper (optional for physical measuring) |
| **Hardware Being Fitted** | Raspberry Pi 3, MPI3508 3.5" HDMI Display-B V1.2, Kaysuda SP100U USB Speakerphone (Ø 80 × 32 mm) |
| **STEM Standards** | **NGSS MS-ETS1-1** (Define criteria & constraints), **NGSS MS-ETS1-2** (Evaluate competing design solutions), **NGSS MS-ETS1-4** (Develop a model for iterative testing), **ISTE 1.4a & 1.4d** (Innovative Designer) |

### Learning Objectives
By the end of this 45-minute lesson, students will be able to:
1. **Measure** physical electronic components (width, height, depth, diameter) using a ruler/digital caliper or manufacturer datasheet and calculate **3D-printing clearance (+1 to +2 mm)**.
2. **Create** a 3D hollow robot body in Onshape using beginner solid-modeling tools: **Sketch**, **Dimension**, **Extrude (New / Add / Remove)**, **Fillet**, and **Shell**.
3. **Design** simple interior holding spaces and acoustic openings without over-complicating the geometry.
4. **Separate** decorative keys/buttons into their own **Part Studio** so they can be 3D-printed in different colors and glued onto the main body after printing.
5. **Export** watertight **STL** files in millimeters ready for 3D-printer slicing.

### 45-Minute Pacing Guide

| Time | 5E Phase | Activity |
| :--- | :--- | :--- |
| **0:00 – 0:05** (5 min) | **Engage** | Introduce the BMO robot engineering challenge & inspect the real electronic components that must fit inside. |
| **0:05 – 0:13** (8 min) | **Explore** | Learn how to measure real parts (caliper/ruler + datasheet) and add **clearance/tolerance** to build our CAD dimension table. |
| **0:13 – 0:18** (5 min) | **Explain** | Quick tour of Onshape's 5 core beginner tools (`Sketch`, `Extrude`, `Fillet`, `Shell`, `Part Studios`). |
| **0:18 – 0:40** (22 min) | **Elaborate** | Guided step-by-step modeling in Onshape (Main Body → Cutouts → Simple Speaker Ring → Back Cover → Separate Glue-On Buttons → Export STL). |
| **0:40 – 0:45** (5 min) | **Evaluate** | Run the Design Verification Checklist, export STL files, and complete the self-assessment rubric. |

---

## Phase 1 — Engage (5 min): The Engineering Challenge

Every real robot starts with a **mechanical enclosure**—a protective shell that holds electronics safely while giving the robot personality. Our goal in Part 1 is to design a beginner-friendly, **3D-printable BMO shell** that:
- Protects a **Raspberry Pi 3** and **3.5" HDMI screen** so the animated face shines cleanly through the front window.
- Holds a round **USB speakerphone** simply and securely on the bottom floor with open vents so sound travels clearly in and out.
- Keeps the decorative game buttons as **separate 3D-printed parts** so you can print them in bright colors (yellow, red, green, cyan, dark blue) and **glue them onto the front** after printing!

---

## Phase 2 — Explore (8 min): How to Get the Dimensions of Real Parts

Before drawing a single line in 3D CAD, engineers **never guess sizes**. You get exact dimensions in **two ways**:

### Method A: Measure Physically with a Ruler or Digital Caliper
1. Always measure in **millimeters (mm)**—3D printers and CAD software use millimeters as the standard unit.
2. Zero (`0.00`) your digital caliper before measuring.
3. Measure the **outermost edges** (including connectors or overhangs) for **Width**, **Height**, **Depth**, and **Diameter (Ø)** (the distance straight across the widest part of a circle).

| Digital Caliper Measurement | Raspberry Pi 3 Board Reference |
| :---: | :---: |
| ![Digital caliper showing millimeter measurement](images/ref_digital_caliper.jpg) | ![Raspberry Pi 3 single-board computer](images/ref_raspberry_pi_3.png) |
| *Source: Wikimedia Commons — [Digital_caliper.jpg](https://commons.wikimedia.org/wiki/File:Digital_caliper.jpg)* | *Source: Wikimedia Commons — [Raspberry_Pi_3_(24651527564).png](https://commons.wikimedia.org/wiki/File:Raspberry_Pi_3_(24651527564).png)* |

### Method B: Read the Official Datasheet
When parts have exact screen openings or circuit board outlines, check the manufacturer's datasheet:
- **Raspberry Pi 3:** `85.0 × 56.0 mm` PCB (~`17 mm` tall with USB ports).
- **MPI3508 3.5" HDMI Display-B V1.2** *(Source: [LCD-Wiki 3.5inch HDMI Display-B](http://www.lcdwiki.com/3.5inch_HDMI_Display-B))*:
  - Board size: `85.51 × 60.60 mm`
  - **Active viewable screen area:** `73.44 × 48.96 mm`
- **Kaysuda SP100U USB Speakerphone:** Circular body with **Diameter `Ø 80 mm`** and **Thickness `32 mm`**.

### The Golden Rule of 3D Printing: Always Add Clearance!
Plastic shrinks slightly as it cools on a 3D printer. If you make a hole **exactly** `80.0 mm` for an `80.0 mm` speakerphone, it will be **too tight**!
> **Engineering Rule:** Add **`+1 mm` to `+2 mm`** of **clearance (tolerance)** to openings and holders so real hardware drops in smoothly.

![Step 0: Measuring Real Hardware and Calculating CAD Dimensions](images/00_measuring_hardware_guide.png)

### Our Master CAD Dimension Table

| Component | Real Measured Size | Clearance / Margin | What We Draw in Onshape |
| :--- | :--- | :--- | :--- |
| **BMO Outer Shell** | Must fit all parts + cables | Roomy interior (`3.5 mm` walls) | **`136 × 92 × 172 mm`** (`8 mm` corner fillet) |
| **Front Screen Cutout** | `73.4 × 49.0 mm` active screen | `+1.5 mm` opening clearance | **`75 × 50 mm`** (`101 mm` from bottom) |
| **Front Floppy Vent** | Sound & mic airflow slot | Simple decorative + functional slot | **`46 × 5 mm`** (below screen) |
| **Bottom Speaker Ring** | `Ø 80 mm` Kaysuda SP100U | `+2 mm` slip-fit clearance | **`Ø 82 mm` inner / `Ø 88 mm` outer**, **`10 mm` tall** |
| **Side Speaker Vents** | Sound exit for SP100U | Simple 3-hole row | **3 × `Ø 8 mm` circles** on right wall |
| **Simple Back Cover** | `129 × 165 mm` open back | `-1 mm` slip-fit clearance | **`128 × 164 × 3.5 mm`** + **`14 × 12 mm`** power notch |
| **Decorative Buttons** | Separate glue-on parts | Printed flat, glued on front | **`4 mm` thick** (D-Pad, Triangle, 2 Circles, 2 Pills) |

---

## Phase 3 — Explain (5 min): Onshape Beginner Cheat Sheet

Every 3D model in this lesson uses just **five simple building blocks**:
- **Sketch (2D):** Draw flat shapes (rectangles, circles, triangles) on a flat plane or face.
- **Dimension (`D`):** Type exact millimeter numbers so your sketch locks to real measurements.
- **Extrude (`Shift + E`):** Push a 2D sketch into 3D—choose **New/Add** to build material or **Remove** to cut holes!
- **Fillet (`Shift + F`):** Round sharp edges smoothly.
- **Shell:** Hollow out a solid block in one click by removing one face and setting wall thickness.

**Color Guide in the Screenshots Below:**
- **Red boxes (`1`, `2`, ...):** Where to **click**.
- **Amber/Gold boxes:** Exact **parameters/numbers** to type.
- **Green boxes:** Click the **Green Checkmark (`✓`)** to confirm and finish the step.

---

## Phase 4 — Elaborate (22 min): Step-by-Step Design in Onshape

### Part A: Create Your Document & Set Millimeters (2 min)

#### Step 1 — Create a New Document
1. Sign in to `https://cad.onshape.com` with your own Onshape account.
2. Click the blue **Create** button in the top-left corner, then click **Document...**.
3. Name your document **`BMO Robot - Design`** and click **Create**.

![Step 1: Click Create then Document in Onshape](images/step_01_create_document.png)

#### Step 2 — Set Workspace Units to Millimeters
1. Click the document menu **`☰`** (top-left, next to the Onshape logo) and select **Workspace units...**.
2. Set **Length default unit** to **`Millimeter`**.
3. Click the **Green Checkmark (`✓`)**.

![Step 2: Set Workspace units to Millimeter](images/step_02_workspace_units.png)

---

### Part B: Build the Main BMO Body (6 min)

#### Step 3 — Sketch the Base Footprint (`136 × 92 mm`)
1. Click **Sketch** (top-left toolbar), then click **Top** in the Features list on the left.
2. Press **`N`** on your keyboard to look straight down at the Top plane.
3. Select **Center point rectangle** (shortcut **`R`**) and click the **Origin** center dot.
4. Drag outward, click once, and immediately type **`136`** + `Enter`, then **`92`** + `Enter`.
5. Click the **Green Checkmark (`✓`)** to finish `Sketch 1`.

![Step 3: Sketch 136 x 92 mm base rectangle on Top plane](images/step_03_body_sketch.png)

#### Step 4 — Extrude the Body Upward (`172 mm`)
1. Press **`Shift + 7`** for a 3D Isometric view, then click **Extrude** (`Shift + E`).
2. Select **`Sketch 1`** as the face to extrude.
3. Set **Depth** = **`172 mm`**, press `Enter`, and press **`F`** to fit the whole block on screen.
4. Click the **Green Checkmark (`✓`)**.

![Step 4: Extrude main body to 172 mm height](images/step_04_body_extrude.png)

#### Step 5 — Round the 4 Vertical Corners (`Fillet 8 mm`)
1. Click **Fillet** (`Shift + F`).
2. Click all **4 vertical outer edges** of your block (use your keyboard arrow keys to rotate around and grab the back edges).
3. Set **Radius** = **`8 mm`**.
4. Click the **Green Checkmark (`✓`)**.

![Step 5: Fillet the 4 vertical outer edges with 8 mm radius](images/step_05_body_fillet.png)

#### Step 6 — Hollow Out the Inside (`Shell 3.5 mm`)
1. Rotate to see the **Back** face (click **Back** on the View Cube, then tap arrow keys twice to angle it slightly).
2. Click the **Shell** tool in the top toolbar.
3. Click the flat **Back face** to add it to **Faces to remove**—watch the whole inside open up automatically!
4. Set **Shell thickness** = **`3.5 mm`**.
5. Click the **Green Checkmark (`✓`)**.

![Step 6: Shell the body to 3.5 mm thickness removing the Back face](images/step_06_body_shell.png)

---

### Part C: Simple Openings & Simple Inside Holder (7 min)

*Design tip: Keeping the inside simple makes your first 3D print reliable and gives you plenty of room for wires, the HDMI bridge, and easy assembly!*

#### Step 7 — Sketch the Front Screen Window & Floppy Vent Slot
1. Click **Front** on the View Cube and press **`F`**.
2. Click **Sketch**, then click the flat **Front face** of BMO.
3. Draw the **Screen Window** using **Center point rectangle (`R`)** centered horizontally in the upper half: width = **`75 mm`**, height = **`50 mm`**.
4. Use **Dimension (`D`)** to set the distance from the bottom edge of BMO to the bottom edge of the screen = **`101 mm`**.
5. Draw the **Floppy Vent Slot** right below the screen: width = **`46 mm`**, height = **`5 mm`**.
6. Click the **Green Checkmark (`✓`)** to finish `Sketch 2`.

![Step 7: Sketch 75 x 50 mm screen window and 46 x 5 mm floppy vent on Front face](images/step_07_front_cutout_sketch.png)

#### Step 8 — Cut the Screen & Floppy Slot (`Extrude → Remove 10 mm`)
1. Click **Extrude** (`Shift + E`) and click the **`Remove`** tab at the top of the dialog.
2. Select **`Sketch 2`** in the left Features list so both openings are chosen.
3. Set **Depth** = **`10 mm`** (cleanly cuts through the `3.5 mm` front wall).
4. Click the **Green Checkmark (`✓`)**.

![Step 8: Extrude Remove 10 mm to cut screen window and floppy slot](images/step_08_front_cutout_extrude.png)

#### Step 9 — Sketch the Simple Bottom Speakerphone Ring (`Ø 82` & `Ø 88 mm`)
1. Press **`P`** to hide the default planes for a cleaner view. Rotate to look down inside the open back at the **inside bottom floor**.
2. Click **Sketch**, click the **inside bottom floor face**, and press **`N`** + **`F`**.
3. Select **Center point circle (`C`)**, click the center Origin dot, and draw two concentric circles:
   - **Inner circle:** **`82 mm`** *(holds our `Ø 80 mm` Kaysuda SP100U with `2 mm` clearance!)*
   - **Outer circle:** **`88 mm`** *(creates a strong `3 mm` ring wall)*
4. Click the **Green Checkmark (`✓`)**.

![Step 9: Sketch concentric 82 mm and 88 mm circles on inside bottom floor](images/step_09_speaker_ring_sketch.png)

#### Step 10 — Extrude the Speakerphone Ring (`Add 10 mm`)
1. Orbit back to look inside the open back of BMO.
2. Click **Extrude** (`Shift + E`), select the **`Add`** tab, and click **ONLY the thin ring strip** between the `82 mm` and `88 mm` circles.
3. Set **Depth** = **`10 mm`** pointing upward inside the body.
4. Click the **Green Checkmark (`✓`)**.

![Step 10: Extrude Add 10 mm to create simple speakerphone holder ring](images/step_10_speaker_ring_extrude.png)

#### Step 11 — Cut 3 Simple Side Speaker Vents (`Ø 8 mm`)
1. Click **Right** on the View Cube, start a **Sketch** on the flat **Right** outer face, and draw **3 circles (`C`)** in a neat horizontal row near the lower third (aligned with the speakerphone space inside), each **`8 mm`** diameter. Close the sketch.
2. Click **Extrude** (`Shift + E`), switch to **`Remove`**, select `Sketch 4`, and set **Depth** = **`10 mm`**.
3. Click the **Green Checkmark (`✓`)**.

![Step 11: Extrude Remove 10 mm to cut 3 side speaker vent holes](images/step_11_side_vents_extrude.png)

---

### Part D: Simple Back Cover (2 min)

#### Step 12 — Create a Simple Back Cover with Power Notch (`Part Studio 2`)
1. Click the **`+`** icon at the bottom-left tab bar → **Create Part Studio** (`Part Studio 2`).
2. Start a **Sketch** on the **Top** plane (`N`):
   - Draw a Center point rectangle **`128 × 164 mm`** (fits cleanly inside the `129 × 165 mm` back opening).
   - Draw a small **`14 × 12 mm`** rectangle along the bottom-center edge for the Raspberry Pi power cable notch. Close the sketch.
3. Click **Extrude** (`Shift + E`), select **only the main cover area** (leaving the `14 × 12 mm` power notch open!), and set **Depth** = **`3.5 mm`**.
4. Click the **Green Checkmark (`✓`)**.

![Step 12: Simple 128 x 164 x 3.5 mm back cover with bottom power cable notch](images/step_12_back_cover_extrude.png)

---

### Part E: Separate Decorative Keys & Buttons to Glue On After Printing (4 min)

> **Why design the buttons in a separate Part Studio?**
> BMO's buttons are purely decorative—designing them separately lets you **3D-print each button in its iconic color** (yellow, red, green, cyan, dark blue) on any 3D printer, then simply **glue them onto the flat front of BMO** with craft glue or superglue!

#### Step 13 — Sketch All 6 Decorative Buttons (`Part Studio 3`)
1. Click **`+`** (bottom-left) → **Create Part Studio** (`Part Studio 3`).
2. Start a **Sketch** on the **Top** plane (`N`), and draw these 6 simple shapes spaced slightly apart:
   - **Yellow D-Pad (`+`):** Two overlapping Center point rectangles on the same center: **`26 × 8 mm`** and **`8 × 26 mm`**.
   - **Cyan Triangle:** 3-sided **Inscribed Polygon** (`Ø 8 mm` inscribed circle).
   - **Red Big Button:** Circle **`Ø 19 mm`**.
   - **Green Small Button:** Circle **`Ø 11.5 mm`**.
   - **Two Dark-Blue Pill Buttons:** Two rectangles, each **`15 × 5 mm`**.
3. Click the **Green Checkmark (`✓`)**.

![Step 13: Sketch all 6 decorative buttons flat in Part Studio 3](images/step_13_buttons_sketch.png)

#### Step 14 — Extrude All 6 Buttons (`4 mm` Thick)
1. Press **`Shift + 7`** (Isometric) and click **Extrude** (`Shift + E`) on the **`New`** tab.
2. Click **`Sketch 1`** in the left Features list (this selects every closed button shape at once!).
3. Set **Depth** = **`4 mm`**. Notice Onshape automatically creates **`Parts (6)`** in the bottom-left list—6 independent glue-on pieces!
4. Click the **Green Checkmark (`✓`)**.

![Step 14: Extrude 4 mm to create 6 separate 3D-printable buttons](images/step_14_buttons_extrude.png)

---

### Part F: Export STL Files & Post-Print Assembly (1 min)

#### Step 15 — Export STL Files for 3D Printing
1. Switch back to **`Part Studio 1`**, right-click **`Part 1`** in the bottom-left Parts list, and click **Export...**.
2. Set **Format** = **`STL`**, **STL Format** = **`Binary`**, and **Units** = **`Millimeter`**.
3. Click **Export** to download your `.stl` file! Repeat for **`Part Studio 2`** (Back Cover) and **`Part Studio 3`** (Decorative Buttons).

![Step 15: Export Part as Binary STL in Millimeters](images/step_15_export_stl.png)

#### After 3D Printing: Glue & Drop-In Assembly
- **Print Tip:** Place the **flat front face** of the main body down on the 3D printer build plate—it prints cleanly with **zero supports**!
- Glue the 6 colored decorative buttons onto the front of BMO using the layout below, place the Raspberry Pi 3 + MPI3508 behind the `75 × 50 mm` screen window, drop the Kaysuda SP100U into the bottom `Ø 82 mm` ring, route the power cable through the back notch, and close the back cover!

![After 3D Printing: Glue Decorative Buttons and Drop Hardware Inside](images/16_glue_and_assemble_guide.png)

---

## Phase 5 — Evaluate (5 min): Student Self-Check & STEM Rubric

### Design Verification Checklist
Before submitting your `.stl` files, verify every box:
- [ ] Workspace units are set to **Millimeter (mm)**.
- [ ] Main body is **`136 × 92 × 172 mm`** with **`8 mm`** vertical fillets and **`3.5 mm`** hollow shell walls.
- [ ] Front screen cutout is **`75 × 50 mm`** (larger than the `73.4 × 49.0 mm` active screen!).
- [ ] Bottom speakerphone ring has **`Ø 82 mm`** inner diameter (larger than the `Ø 80 mm` Kaysuda SP100U!) and **`10 mm`** height.
- [ ] Side vent holes and front floppy slot go all the way through the wall (`Remove 10 mm`).
- [ ] Simple back cover (`Part Studio 2`) is **`128 × 164 × 3.5 mm`** with an open **`14 × 12 mm`** power cable notch.
- [ ] Decorative buttons (`Part Studio 3`) are **6 separate parts**, **`4 mm`** thick, ready to print separately and glue on.
- [ ] Exported as **STL** in **Millimeter** units.

### STEM Assessment Rubric

| Criterion | Emerging (1) | Developing (2) | Proficient (3) | Exemplary (4) |
| :--- | :--- | :--- | :--- | :--- |
| **Measurement & Tolerance (MS-ETS1-1)** | Dimensions guessed without clearance. | Some part dimensions accurate; missing clearance on openings. | All real hardware measured accurately with `+1–2 mm` clearance applied. | Accurate measurements + clearly explains why clearance prevents fit failure. |
| **3D Solid Modeling Skills (ISTE 1.4a)** | Incomplete sketch or un-hollowed solid block. | Body extruded & shelled, but cutouts or fillets incomplete. | Cleanly completed Sketch, Extrude (Add/Remove), Fillet, and Shell features. | Clean, fully organized feature tree across all 3 Part Studios with zero errors. |
| **Design for 3D Printing & Assembly (MS-ETS1-4)** | Buttons merged onto body or no openings for cables/sound. | Separate buttons created, but missing cable notch or sound vents. | Separate glue-on buttons, clean power notch, and acoustic vents ready to print. | Print-ready STLs verified in millimeters with thoughtful layout and finish. |

### Reflection Questions
1. Why did we make the bottom speakerphone ring **`82 mm`** wide when the real Kaysuda SP100U measures **`80 mm`**?
2. What is one advantage of designing the decorative keys in **Part Studio 3** separately instead of modeling them directly onto the front face of BMO?
3. Look at the hollow inside of your BMO design—what would happen to the sound if we forgot to cut the floppy slot and side vent holes?

---

## Image Sources & Credits
- **Onshape UI Screenshots (Steps 1–15):** Captured live from [Onshape](https://cad.onshape.com) and annotated for educational use.
- **Digital Caliper Reference Photo:** Wikimedia Commons, [File:Digital_caliper.jpg](https://commons.wikimedia.org/wiki/File:Digital_caliper.jpg).
- **Raspberry Pi 3 Reference Photo:** Wikimedia Commons, [File:Raspberry_Pi_3_(24651527564).png](https://commons.wikimedia.org/wiki/File:Raspberry_Pi_3_(24651527564).png).
- **MPI3508 3.5" HDMI Display-B V1.2 Technical Dimensions:** [LCD-Wiki 3.5inch HDMI Display-B Datasheet](http://www.lcdwiki.com/3.5inch_HDMI_Display-B).
- **Measurement & Assembly Diagrams (`00` & `16`):** Original educational engineering diagrams created for this Project-Based Learning lesson.
