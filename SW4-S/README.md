# SW4-S Tier IV Supercert — competition integration

**Prerequisites** SW4-00 through SW4-06

Lead a training-robot integration from design review through a supervised match rehearsal.

## Set up the exercise

See the [training setup](../fixtures/README.md). Use `../fixtures/capstone-matrix.md`. Run hardware gates in order. Include logs with trace identifiers, both alliance checks and a deploy/rollback rehearsal.

## Procedure

1. Deliver a versioned release combining field-relative swerve, pose estimation with AprilTags, a selectable PathPlanner routine and a Tier III mechanism.
2. Run the packet’s nominal, vision loss, stale measurement, interruption and restored-release cases. Include red/blue path verification and both simulation and approved hardware evidence.
3. Hand off controls, status, fallback auto and rollback instructions, then explain one design tradeoff and diagnose a previously unseen fixture fault.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- All individual certs are recorded. Three nominal repetitions meet agreed limits and each fault case reaches the expected safe behavior.
- An independent proctor can rerun the checks from the submitted SHA, configuration and evidence.

## Preparation

- [PathPlanner AutoBuilder](https://pathplanner.dev/pplib-build-an-auto.html)
- [LimelightLib and AprilTags](https://docs.limelightvision.io/docs/docs-limelight/apis/limelight-lib)
- [WPILib data logs](https://docs.wpilib.org/en/stable/docs/software/telemetry/datalog.html)
- [Driver Station log viewer](https://docs.wpilib.org/en/stable/docs/software/driverstation/driver-station-log-viewer.html)
