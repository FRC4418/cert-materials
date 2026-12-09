# SW3-05 Proctor rubric

Student ____________________  Proctor ____________________  Date __________

Commit and software versions ____________________  Test mode and fixture ____________________

## Before the attempt

Agree on bounds and starting conditions and record them below. Use the [training setup](../fixtures/README.md).

Switch from auto to teleop while auto owns the mechanism. Start a second auto after disable and check all stored outcomes reset.

## Required checks

- [ ] Two autonomous starts are independent. The safe selection commands no motion.
- [ ] Teleop never inherits a running auto or stale mechanism demand.
- [ ] Evidence includes the commit, reproducible steps, and the student’s explanation.

**Recorded limits and evidence** ________________________________________

**Result** PASS / RETEST. Every required check must pass. Record missed cases and rerun those and affected regression cases after changes.

**Retest cases and sign-off** ________________________________________
