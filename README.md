# FRC 4418 Certification Materials

This repository contains the runnable Java projects used by the Tier I software certifications. Each `SW1-xx` directory is the exact folder named in the certification document.

## Get the materials

Install Git, then clone this repository:

```text
git clone https://github.com/frc4418/cert-materials.git
```

Open the cloned `cert-materials` folder. Choose the directory that matches the certification ID, for example `SW1-04` for Methods, Parameters, and Scope.

## Run a certification project

Use a Java Development Kit (JDK) that supports Java 8 or later. In the selected certification directory, run:

```text
javac *.java
java ProctorTest
```

The student edits only the starter files named in that folder's `README.md`. `ProctorTest.java` is the proctor's unchanged behavior check. The program prints a full passing count when the required work is complete.

`SW1-15` intentionally starts with broken files. Its README gives the three exact compile-and-run commands. `SW1-S` is the Tier I supercert; run `javac *.java`, then `java ProctorTest`, then `java ProgressTracker`.

## Tier II through IV

- Tier II `SW2-xx` and `SW2-S`: WPILib foundations, controller bindings and supervised motor work.
- Tier III `SW3-xx` and `SW3-S`: mechanisms, feedback, simulation and command-based autonomous.
- Tier IV `SW4-xx` and `SW4-S`: drivetrain, vision, planned autonomous and competition integration.

Open the matching folder for student instructions and the proctor rubric. Use the [training setup](fixtures/README.md), [progression audit](fixtures/progression.md), and [capstone matrix](fixtures/capstone-matrix.md) for Tiers III and IV.
