# SW4-05 PathPlanner and autonomous integration

**Prerequisites** SW4-04 SW4-01

Connect path planning to robot-relative drive outputs, pose reset and mechanism events.

## Set up the exercise

See the [training setup](../fixtures/README.md). Use a short training path with one named event for a mechanism subsystem. Declare the path constraints, start pose and field model. Log red/blue start and finish in the same field origin.

## Procedure

1. Configure AutoBuilder from the correct pose, measured robot-relative speed and drive adapters using the pinned PathPlanner version.
2. Create a constrained path and two auto choices with Do Nothing default. Register a named mechanism event before loading the auto. Validate alliance flipping exactly once and verify start pose.
3. Run both alliance cases in simulation or replay. Execute a supervised marked-floor trial after the drivetrain gate. Test abort and teleop takeover.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- The selected path and event execute in order within agreed final pose error.
- Conflicting drivetrain requirements are avoided, and abort leaves a controllable robot with mechanism idle.

## Preparation

- [PathPlanner AutoBuilder](https://pathplanner.dev/pplib-build-an-auto.html)
- [PathPlanner setup](https://pathplanner.dev/pplib-getting-started.html)
- [Autonomous chooser](https://docs.wpilib.org/en/stable/docs/software/dashboards/smartdashboard/choosing-an-autonomous-program-from-smartdashboard.html)
