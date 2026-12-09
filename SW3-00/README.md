# SW3-00 Simulation and repeatable tests

**Prerequisites** SW2-S

Run a desktop robot and distinguish pure logic, simulated I/O, and physical validation.

## Set up the exercise

See the [training setup](../fixtures/README.md). Run `./gradlew build`, `./gradlew test` and `./gradlew simulateJava` from the generated project. On Windows use `./gradlew.bat` in PowerShell. Use Sim GUI and its Driver Station panel.

## Procedure

1. Run the baseline build, tests and Sim GUI using a Java 2026 Command Robot project.
2. Toggle simulated enable and disable and record the observed subsystem state.
3. Inject a fake input into a pure Java or JUnit test and prove the test detects a deliberately wrong expectation.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Build and tests run from a clean checkout.
- Evidence shows an output request becoming safe on disable and a test that fails before the fix.

## Preparation

- [Robot simulation](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-simulation/introduction.html)
- [WPILib unit tests](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-simulation/unit-testing.html)
