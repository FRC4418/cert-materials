# SW4-04 AprilTag vision and measurement fusion

**Prerequisites** SW4-03

Calibrate robot-to-camera transform, use the official field layout for the chosen season and fuse accepted samples by capture time.

## Set up the exercise

See the [training setup](../fixtures/README.md). Use `../fixtures/vision.csv`. Evaluate one synthetic sample per row relative to the row’s supplied estimate. Use age 0–0.25 s, innovation ≤1.0 m, a new capture timestamp and matching blue frame. Real limits require calibration and repeatable evidence.

Use the [practice checks](../fixtures/practice-checks.md) to build your unit tests.

## Procedure

1. Verify a known static pose and estimate translation and heading quality. Keep odometry and vision in one fixed field origin.
2. Replay valid, stale, duplicate, wrong-frame, outlier and no-target samples. Assign uncertainty from quality and fuse accepted samples at capture time in the estimator’s timebase.
3. Compare odometry and fused traces against truth during motion and after vision is lost.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Invalid samples are rejected with logged reasons and cannot snap the pose.
- A valid sample improves or preserves the agreed error budget. Odometry continues after loss of vision.

## Preparation

- [LimelightLib and AprilTags](https://docs.limelightvision.io/docs/docs-limelight/apis/limelight-lib)
- [Pose estimators](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/state-space/state-space-pose-estimators.html)
- [WPILib coordinate systems](https://docs.wpilib.org/en/stable/docs/software/basic-programming/coordinate-system.html)
