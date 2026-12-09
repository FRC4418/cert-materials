# SW4-01 Characterization, feedforward and motion profiles

**Prerequisites** SW4-00

Use characterization evidence and bounded motion constraints to improve a mechanism beyond PID alone.

## Set up the exercise

See the [training setup](../fixtures/README.md). Use `../fixtures/characterization.csv` to fit the training-model equation V = kS·sign(v) + kV·v + kA·a. Use the same goal and disturbance for the two controllers and compare plots.

## Procedure

1. Use the supplied voltage/velocity fixture or an approved SysId dataset. Explain quasistatic versus dynamic tests and identify the relevant voltage, velocity and acceleration units.
2. Fit or extract feedforward terms and compare feedback-only with profiled feedback plus feedforward over identical moves.
3. Pick acceleration and speed constraints, verify travel and output clamps, and repeat with a disturbance.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Report unit-consistent gains, profile constraints and a plot. Demonstrate improved or justified tradeoffs using peak error, settling and saturation.
- Loss of feedback still reaches the safe state.

## Preparation

- [System identification](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/system-identification/introduction.html)
- [Feedforward](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/feedforward.html)
- [Trapezoidal profiles](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/trapezoidal-profiles.html)
