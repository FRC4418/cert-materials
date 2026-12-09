# Sensor and vision practice checks

The CSV files in this directory contain immutable assessment inputs. Keep one copy unchanged and save your program's outputs beside it. Use these cases first in a pure unit test, then run the same boundary checks through the robot adapter in simulation.

## SW3-01 conversion

For the training fixture, use five motor turns per wheel turn and a 0.20 m circumference. The following rows give input turns and turns per second, then expected meters and meters per second.

| Turns | Turns/s | m | m/s |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 10 | 5 | 0.40 | 0.20 |
| −5 | −10 | −0.20 | −0.40 |

Test a reference reset in a separate run. At 100 ms of age the sample is valid if all other health checks pass. At 101 ms it is stale. A missing value never counts as a fresh zero.

## SW4-04 decision table

Evaluate frame, tag count, capture time, duplicate status and innovation using the bounds in the proctor rubric. In addition to vision.csv, exercise exact thresholds, nonfinite values and a short delayed sequence. The estimator must retain its last continuous odometry result when no vision sample qualifies.
