# SW4-03 Odometry, pose reset and estimator inputs

**Prerequisites** SW4-02

Track position in the field frame and explain drift without relying on a camera.

## Set up the exercise

See the [training setup](../fixtures/README.md). Ground truth for the straight fixture is +1 m field X at heading 0 when four forward-facing wheels each advance +1 m. Reset to (2 m, 1 m, 90°) with the same wheel samples. A repeated stationary sample must preserve the reset pose.

## Procedure

1. Feed consistent module distances and gyro heading into odometry or a pose estimator. Document timestamp, module order and origin.
2. Run straight, strafe, rotation and return-to-start traces. Compare to ground truth and locate a sign or scale error.
3. Reset to a known starting pose using current gyro and module positions, then prove the next update is continuous.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Known motion and initial reset agree with the fixture ground truth within stated bounds.
- Student measures drift and distinguishes absolute pose from robot-relative motion.

## Preparation

- [Swerve odometry](https://docs.wpilib.org/en/stable/docs/software/kinematics-and-odometry/swerve-drive-odometry.html)
- [Pose estimators](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/state-space/state-space-pose-estimators.html)
- [WPILib coordinate systems](https://docs.wpilib.org/en/stable/docs/software/basic-programming/coordinate-system.html)
