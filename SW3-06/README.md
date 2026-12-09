# SW3-06 Telemetry and fault isolation

**Prerequisites** SW3-05

Distinguish control, configuration, power and communications problems using time-aligned logs.

## Set up the exercise

See the [training setup](../fixtures/README.md). Use `../fixtures/fault-traces.csv`. Treat validity and applied voltage separately from operator demand. Pair the time and record number in each evidence item.

## Procedure

1. Log robot mode, command outcome, sample validity, demand, output and measured state. View live values using NetworkTables and a dashboard.
2. Reproduce one planted software fault and one planted device or communications fault using fixtures or provided samples.
3. Compare robot and Driver Station logs, isolate the earliest relevant change, and rerun the same procedure after the fix.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Submission includes timestamped before/after evidence and a justified root cause.
- Logs separate a zero demand, an inhibited output and a missing measurement.

## Preparation

- [WPILib data logs](https://docs.wpilib.org/en/stable/docs/software/telemetry/datalog.html)
- [Driver Station log viewer](https://docs.wpilib.org/en/stable/docs/software/driverstation/driver-station-log-viewer.html)
- [NetworkTables](https://docs.wpilib.org/en/stable/docs/software/networktables/networktables-intro.html)
