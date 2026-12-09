# SW3-03 Closed-loop position and velocity

**Prerequisites** SW3-02

Compare open-loop voltage with feedback control. Choose gains, units and tolerances for position and velocity.

## Set up the exercise

See the [training setup](../fixtures/README.md). Suggested SIM goals are 0.50 m position and 1.00 m/s velocity, each within 0.05 of its own units for 0.20 s, within 3 s and ±6 simulated volts. Use a plant capable of these targets and preserve the same disturbance across comparisons.

## Procedure

1. Use low-output simulated steps. Tune proportional control first, then justify any derivative or integral term and demonstrate reset and saturation handling.
2. Implement or configure a velocity loop and a position loop. Log request, measured value, error, and applied output. Use a stable in-tolerance window for completion.
3. Repeat with a load change and sensor fault. Check output limit and stop behavior.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Both modes satisfy the proctor’s predeclared units, tolerances and settling windows within output bounds.
- Student explains overshoot, steady-state error, loop period and on-controller versus roboRIO control.

## Preparation

- [WPILib PID control](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/pidcontroller.html)
- [Phoenix 6 PID and profiling](https://v6.docs.ctr-electronics.com/en/stable/docs/api-reference/device-specific/talonfx/basic-pid-control.html)
