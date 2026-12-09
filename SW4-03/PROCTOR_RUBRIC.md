# SW4-03 Proctor rubric

Student ____________________  Proctor ____________________  Date __________

Commit and software versions ____________________  Test mode and fixture ____________________

## Before the attempt

Agree on bounds and starting conditions and record them below. Use the [training setup](../fixtures/README.md).

Require distinct tests for stationary, rotation, straight, strafe and reset. The reset stores the current wheel baselines and gyro offset. Suggested simulation tolerance is 0.02 m and 2°.

## Required checks

- [ ] Known motion and initial reset agree with the fixture ground truth within stated bounds.
- [ ] Student measures drift and distinguishes absolute pose from robot-relative motion.
- [ ] Evidence includes the commit, reproducible steps, and the student’s explanation.

**Recorded limits and evidence** ________________________________________

**Result** PASS / RETEST. Every required check must pass. Record missed cases and rerun those and affected regression cases after changes.

**Retest cases and sign-off** ________________________________________
