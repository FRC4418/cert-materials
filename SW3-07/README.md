# SW3-07 Peer review, dependencies and recovery

**Prerequisites** SW3-06

Work on a training branch with reproducible dependencies and a reversible change.

## Set up the exercise

See the [training setup](../fixtures/README.md). Create a temporary repository or fork. On one branch change a timeout and on another add the unit to the same configuration line. Resolve it to preserve both edits, run checks and show the final patch.

## Procedure

1. Record WPILib, JDK and vendordep versions. Compare the vendor API docs with the checked-in dependency.
2. Resolve a planted two-branch conflict in a student repository, show the diff and rerun checks.
3. Prepare a draft PR with a review response and demonstrate reverting a dedicated practice commit on a disposable branch.

## Submit to the proctor

Submit the commit SHA, build or test output, test mode and starting conditions, agreed limits, and a timestamped trace or observed measurement for each check. Explain one failure case live.

- Clean checkout builds at the reviewed commit.
- The conflict resolution preserves both intended behaviors, and the practice revert restores the earlier behavior.

## Preparation

- [GitHub pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
