# SW4-S proctor run matrix

Before testing, agree on maximum speeds and output, pose and heading error, stale age, mechanism tolerance and settling time, and the safe behavior by mode. Record who controls enable/disable and the release and rollback SHAs.

| Case | Inject or observe | Pass evidence |
| --- | --- | --- |
| Startup | Boot disabled with approved configuration | Correct SHA, device/pose health and zero drive and mechanism demand |
| Nominal ×3 | Start in marked pose, run selected auto, hand off to teleop | Tolerances met each time, named event runs once, teleop controls recover |
| Both alliances | Replay or simulate the same auto for blue and red | Exactly one path flip and expected start/end pose in the fixed blue origin |
| Missing target | Replay temporary vision loss in motion | Odometry stays continuous and vision-assisted choices use the declared fallback |
| Stale or outlier vision | Replay invalid frame during a known motion | Accepted pose stays continuous, reason and age logged |
| Interrupted auto | Disable during active drivetrain and mechanism then enter teleop | No active auto, outputs stop and new commands respond deliberately |
| Safe fallback | Select Do Nothing, repeat after a fresh startup | No autonomous drive or mechanism demand |
| Restore | On training target, restore approved known-good SHA | Version match, successful disabled checks and drive team handoff |
| Unseen fault | Proctor selects a recorded variant | Student localizes the symptom with telemetry and proposes a reproducible check |

For hardware, record setup, measured result, time, proctor initials and evidence for each test. Use replay for fault injection. Complete the hardware gates in [training setup](README.md).
