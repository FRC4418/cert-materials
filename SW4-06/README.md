# SW4-06 Competition diagnostics and release readiness

**Prerequisites** SW4-05

Commission a reviewed build, isolate match faults and recover the known-good release.

## Set up the exercise

See the [training setup](../fixtures/README.md). Use `../fixtures/fault-traces.csv`. Make a release record with version pins, boot SHA, expected device map, calibration, dry run and known-good SHA.

## Procedure

1. Record dependency versions, SHA, calibration, deploy target, rollback SHA and driver handoff. Practice with a training DS, dashboard and connection modes. Identify radio configuration and field readiness checks with the drive and power leads.
2. Compare short traces containing brownout, high CAN utilization and loop overruns. Identify each cause using distinguishing evidence and confirm one corrective change.
3. Rehearse known-good restore, redeploy verification, disabled-to-auto-to-teleop transitions, and the criteria to select Do Nothing or stop testing.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Release notes and trace identify the deployed build and recovery steps.
- Student demonstrates a reversible recovery and explains what the drive team should see in each failure case.

## Preparation

- [Driver Station log viewer](https://docs.wpilib.org/en/stable/docs/software/driverstation/driver-station-log-viewer.html)
- [Phoenix Tuner X](https://v6.docs.ctr-electronics.com/en/stable/docs/tuner/index.html)
- [WPILib data logs](https://docs.wpilib.org/en/stable/docs/software/telemetry/datalog.html)
- [GitHub pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
