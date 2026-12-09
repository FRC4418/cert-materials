# SW4-00 Robot architecture and integration tests

**Prerequisites** SW3-S

Separate I/O from control logic and establish clear subsystem ownership and startup behavior.

## Set up the exercise

See the [training setup](../fixtures/README.md). Create an immutable input snapshot with units, timestamp and health. Read inputs once per cycle, then decide outputs using that snapshot. Use an injected clock for replay.

## Procedure

1. Define narrow I/O interfaces for drivetrain, mechanism and vision. Inject real, simulated or replay adapters at composition time.
2. Document update order and time sources. Make startup safe if configuration or an input is invalid.
3. Prove the same control logic runs against a fake adapter and record a trace from input through scheduler to output.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- The student can swap adapters without changing the subsystem’s control decisions.
- Startup and interrupted commands leave outputs in the declared safe state.

## Preparation

- [WPILib unit tests](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-simulation/unit-testing.html)
- [Robot simulation](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-simulation/introduction.html)
- [Command compositions](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-compositions.html)
