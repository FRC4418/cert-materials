# SW3-S Tier III Supercert — sensor-controlled mechanism

**Prerequisites** SW3-00 through SW3-07

Own a mechanism from input calibration through a tested teleop and autonomous handoff.

## Set up the exercise

See the [training setup](../fixtures/README.md). Run three nominal cycles and at least one per fault: stale input, failed acquisition and interruption. Save a trace, the SHA and the starting fixture conditions for each case.

## Procedure

1. Starting from a clean project, build a feeder with a beam break, encoder feedback, bounded closed-loop motion, and operator controls.
2. Add Do Nothing and acquire-then-release auto. Log observable outcomes and inject a stale sensor, acquisition timeout and interruption.
3. Submit build and test evidence, a supervised fixture demonstration, a trace for each injected fault, and a reviewed change.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- All individual certs are recorded. Three consecutive nominal cycles meet the agreed tolerance.
- Faults inhibit or cancel motion safely, and the student explains the complete signal path from input to output.

## Preparation

- [Command compositions](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-compositions.html)
- [WPILib data logs](https://docs.wpilib.org/en/stable/docs/software/telemetry/datalog.html)
- [Robot simulation](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-simulation/introduction.html)
