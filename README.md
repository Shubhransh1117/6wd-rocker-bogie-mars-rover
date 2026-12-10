# 6wd-rocker-bogie-mars-rover
DIY 6WD Rocker-Bogie Mars Rover built with a PVC suspension chassis and differential linkage. Features parallel 3+3 skid-steer motors driven either by an ElectroCraze 20D dual-channel ESC or custom 43A single-channel ESCs built from BTS7960 H-bridge modules and salvaged RC servo PCBs—zero coding required.
A rugged, all-terrain **6-Wheel Drive Rocker-Bogie Mars Rover** inspired by NASA's Curiosity/Perseverance suspension geometry. Built using affordable schedule-40 PVC pipes, aluminum differential linkages, high-torque DC gear motors, and a tank-style skid-steer drive system.

## Key Features
- **True Rocker-Bogie Suspension:** Articulated left and right bogies linked via a top differential bar keep all 6 wheels planted over rocks and uneven terrain.
- **Parallel 3+3 Skid-Steer Drivetrain:** Left 3 motors wired in parallel (Channel 1) and right 3 motors wired in parallel (Channel 2).
- **Modular Powertrain Options:**
  - **Option A (Plug & Play):** [ElectroCraze 20D-BD]([https://www.uavmarketplace.in/](https://www.uavmarketplace.in/products/electrocraze-20d-bd-v2-dual-channel-20a-3s-6s-brushed-motor-controller/895789000058916197) Dual-Channel 20A Brushed ESC (45A peak/channel).
  - **Option B (High-Current DIY):** Custom 2x Single-Channel ESCs built using **BTS7960 43A H-Bridge modules** driven by **salvaged RC servo control PCBs** (zero microcontroller programming required).

---

## Repository Contents
- [`Hardware/BOM.csv`](Hardware/BOM.csv) — Complete parts list for chassis and electronics.
- [`Hardware/OptionA_ElectroCraze20D_Wiring.md`](Hardware/OptionA_ElectroCraze20D_Wiring.md) — Wiring guide for the ElectroCraze 20D dual-channel ESC.
- [`Hardware/OptionB_DIY_BTS7960_Servo_ESC.md`](Hardware/OptionB_DIY_BTS7960_Servo_ESC.md) — Schematic, pinout, and safety mods for turning a Servo PCB + BTS7960 into a 43A Brushed ESC.
- [`mechanical/Rocker_Bogie_Dimensions.md`](mechanical/Rocker_Bogie_Dimensions.md) — PVC cut lengths, elbow angles, and differential bar pivot geometry.

---

## Quick Start & Safety Checklist
1. **Verify Motor Stall Current:** Ensure the combined stall current of 3 parallel motors per side stays below **20A continuous** (Option A) or **35A continuous** (Option B).
2. **Match Polarity:** Before sealing PVC joints, test all 3 motors on one side with a 12V source so all three spin forward together.
3. **Transmitter Mixing:** Enable **Elevon / V-Tail / Tank Mixing** on your RC transmitter (e.g., FlySky FS-i6) if driving with a single right-hand stick, or use dual sticks for independent tank control.
