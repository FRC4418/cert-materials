# SW3-05 Selectable autonomous and robot mode transitions

**Prerequisites** SW3-04

Build a bounded autonomous routine and explain scheduler and lifecycle responsibilities.

## Set up the exercise

See the [training setup](../fixtures/README.md). Record runs for no selection, Do Nothing, success, no-piece timeout and disable halfway through acquire. Log the selected option and the actual command outcome.

## Procedure

1. Publish Do Nothing and a sensor-driven autonomous option through a chooser. Use a safe default when no selection exists.
2. Schedule on autonomous entry and cancel the stored command on teleop entry. Check disabled output and re-enable behavior.
3. Run the normal sequence, missing-piece timeout, and mid-auto disable. Demonstrate repeatability after reset.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Two autonomous starts are independent. The safe selection commands no motion.
- Teleop never inherits a running auto or stale mechanism demand.

## Preparation

- [Autonomous chooser](https://docs.wpilib.org/en/stable/docs/software/dashboards/smartdashboard/choosing-an-autonomous-program-from-smartdashboard.html)
- [Command compositions](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-compositions.html)
