# SW3-04 Command composition and mechanism state

**Prerequisites** SW3-03

Coordinate subsystem ownership and asynchronous steps using command groups and explicit outcomes.

## Set up the exercise

See the [training setup](../fixtures/README.md). Use `Commands.sequence` and `Commands.deadline` with separate requirements for the indicator. Log result values such as ACQUIRED, TIMED_OUT, INVALID and INTERRUPTED. Start a fresh command for each run.

## Procedure

1. Create fresh commands for acquire, hold and release. Sequence them and run a nonconflicting indicator in parallel using a deadline.
2. Use timeout and sensor-driven completion. Record acquired versus timeout so only success advances to release.
3. Schedule a competing command, interrupt during each active stage, and check default-command recovery. Map one alternate control and display a fault state on a dashboard or LED.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Every command has the correct requirements.
- Both cancellation and deadline stop outputs. Timeout and invalid data reach a safe state without false success.

## Preparation

- [Command compositions](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-compositions.html)
- [NetworkTables](https://docs.wpilib.org/en/stable/docs/software/networktables/networktables-intro.html)
