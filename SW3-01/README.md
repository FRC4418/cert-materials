# SW3-01 Sensors, units and calibration

**Prerequisites** SW3-00

Read digital and encoder inputs and a gyro. Document polarity, sign, zero, range, validity and sample age.

## Set up the exercise

See the [training setup](../fixtures/README.md). A 5:1 ratio means five motor turns per mechanism turn. A 0.20 m circumference gives 0.40 m after 10 motor turns. Use fixtures at 0, 20, 40, 60 and 80 ms. Mark a sample stale above 100 ms and use a 40 ms debounce.

Use the [practice checks](../fixtures/practice-checks.md) to build your unit tests.

## Procedure

1. Model a beam break with active-low input, a debounced state, and a timestamped validity flag.
2. Convert motor rotations and rotations per second into mechanism units using a documented ratio. Demonstrate reference zero and clockwise versus counterclockwise yaw.
3. Run normal, bouncing, stale, and disconnected cases using fake inputs before a supervised sensor check.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Known inputs produce expected signs and units.
- Bounces do not latch a false piece. Invalid or stale data cannot satisfy a completion condition.

## Preparation

- [Digital inputs](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/sensors/digital-inputs-software.html)
- [Encoders](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/sensors/encoders-software.html)
- [WPILib coordinate systems](https://docs.wpilib.org/en/stable/docs/software/basic-programming/coordinate-system.html)
