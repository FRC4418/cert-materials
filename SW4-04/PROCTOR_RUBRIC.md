# SW4-04 Proctor rubric

Student ____________________  Proctor ____________________  Date __________

Commit and software versions ____________________  Test mode and fixture ____________________

## Before the attempt

Agree on bounds and starting conditions and record them below. Use the [training setup](../fixtures/README.md).

Accept only cases good and late_ok in the fixture. Correlate acceptance/rejection with logs and verify replayed measurements reach the estimator at their capture timestamp. Score separate physical calibration evidence.

## Required checks

- [ ] Invalid samples are rejected with logged reasons and cannot snap the pose.
- [ ] A valid sample improves or preserves the agreed error budget. Odometry continues after loss of vision.
- [ ] Evidence includes the commit, reproducible steps, and the student’s explanation.

**Recorded limits and evidence** ________________________________________

**Result** PASS / RETEST. Every required check must pass. Record missed cases and rerun those and affected regression cases after changes.

**Retest cases and sign-off** ________________________________________
