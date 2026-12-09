# SW4-02 Coordinate frames and swerve commissioning

**Prerequisites** SW4-00

Connect chassis velocity to module states in a version-pinned YAGSL or equivalent team drivetrain.

## Set up the exercise

See the [training setup](../fixtures/README.md). Use module order FL, FR, BL, BR at (+0.30,+0.30), (+0.30,−0.30), (−0.30,+0.30), (−0.30,−0.30) meters. For +1 rad/s and no translation, compute each wheel velocity using (−ωy, ωx).

## Procedure

1. Sketch robot and field axes. Predict module states for pure forward, strafe and rotation. Test field-relative forward at a 90-degree heading.
2. Inspect module order, positions, wheel scale, device map and offsets. Diagnose a swapped module and an offset error in a configuration copy or simulation.
3. Verify optimized module states, speed desaturation and a bounded field-relative teleop drive. Use a supervised blocks check before any floor run.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Cardinal motions and rotation match predictions within declared tolerance.
- Invalid configuration inhibits enable for the training task and module/gyro signs are documented.

## Preparation

- [WPILib coordinate systems](https://docs.wpilib.org/en/stable/docs/software/basic-programming/coordinate-system.html)
- [Swerve kinematics](https://docs.wpilib.org/en/stable/docs/software/kinematics-and-odometry/swerve-drive-kinematics.html)
- [YAGSL version and configuration reference](https://github.com/wpilibsuite/SystemcoreTesting/blob/main/YASS.md#yagsl-yet-another-generic-swerve-library)
