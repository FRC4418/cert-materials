# Upper-tier training setup

Use the team's pinned 2026 Java Command Robot and Commands v2 toolchain. For a fresh project, use WPILib VS Code to create a Java Command Robot project with team number 4418. For vendor exercises the proctor supplies the approved fixture's device map, vendordep JSON files and firmware versions or a training project containing them. Record the WPILib, JDK, vendor, path editor and library versions in the submission. Use the matching season's vendor APIs, field layout and PathPlanner GUI. The 2026 YAGSL format differs from the 2027 format.

From the project root, run `./gradlew build`, `./gradlew test` and `./gradlew simulateJava` as appropriate. Use `./gradlew.bat` in Windows PowerShell. Consult the per-cert README for which physical observations to collect. Begin with a clean build and document how to start the fake or simulated I/O. Check logs and tests before deployment.

## Training fixtures

- [Fault trace](fault-traces.csv) for SW3-06 and SW4-06. Group by case and read by time in seconds. Demand and output are voltage.
- [Characterization data](characterization.csv) for SW4-01. Synthetic samples are already converted into mechanism units. Use real traces for fixture-specific gains.
- [Vision data](vision.csv) for SW4-04. All coordinates are meters in the stated frame. Cases are independent and supply their own estimate, previous capture time and quality flags.
- [Capstone matrix](capstone-matrix.md) for SW4-S.
- [Progression audit](progression.md) cross-references curriculum, assessment evidence and actions in the team's framework.

- [Sensor and vision practice checks](practice-checks.md) for SW3-01 and SW4-04.

## Physical test gates

Start in simulation or replay. The proctor checks the approved training fixture, firmware and device map, secures the mechanism or places the drivetrain on rated supports, and verifies output and current limits with the power lead. The proctor controls enable and disable. Validate stop and disable before floor testing. Run floor tests in a marked clear area at agreed limits. Reproduce brownout, stale sensors, high CAN utilization and other planted communication faults using fake inputs or existing logs. Keep firmware changes, live ID changes and radio administration under the responsible lead's approved procedure.

## Evidence packet

Record project and commit, dependency versions, start state, input case, approved limits, expected and observed state, timestamps, output and disposition. Include raw logs or links accessible to the proctor and record any differences between simulated and physical evidence. A fixture can vary if the proctor records the equivalent checks and maintains the same pass criteria.
