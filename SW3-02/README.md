# SW3-02 Motor configuration and mechanism protection

**Prerequisites** SW3-01

Identify CAN bus and device IDs, inversion, feedback source, current limits and neutral behavior. Apply independent travel protection.

## Set up the exercise

See the [training setup](../fixtures/README.md). In a fake fixture use ±3 V max. At the upper limit test +2 V then −2 V, expecting 0 V then −2 V. With invalid sensing both requests must be inhibited. Simulate a missing home switch to test the timeout.

If the proctor provides a REV SPARK fixture or an archived configuration, use the approved REV Hardware Client version to read its device ID, idle mode, fault state and firmware. Compare these to the same fields in Phoenix Tuner X and explain which settings are persisted.

## Procedure

1. Create a device map and use Phoenix Tuner X to verify the approved bench configuration. On a disconnected fixture or mock, find a duplicate address and a failed configuration status.
2. Implement a voltage-limited output with a directional limit. Test a blocked move, a permitted retreat, and an unknown position.
3. Use a known reference for homing with bounded travel and a timeout. Record safe behavior after startup, fault, disable and re-enable.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- The protected direction, stale inputs, and failed homing inhibit motion. A valid retreat is allowed.
- Configuration source and limits are recorded and the mechanism remains idle until a fresh request.

## Preparation

- [Phoenix 6 PID and profiling](https://v6.docs.ctr-electronics.com/en/stable/docs/api-reference/device-specific/talonfx/basic-pid-control.html)
- [Phoenix Tuner X](https://v6.docs.ctr-electronics.com/en/stable/docs/tuner/index.html)
- [REV Hardware Client](https://docs.revrobotics.com/rev-hardware-client-2)
