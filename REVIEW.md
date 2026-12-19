<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/MoGo-Alt-Optimizer

## What matters

- The tree is a README, a LICENSE and a `.gitignore`; it carries no source, build manifest, or test suite.
- The README names no command, so a change is judged on the files it adds.

## Blocking

- A change that adds a build or test manifest without adding the command that runs it to the README.
- A change that adds source without a line in the README saying what it is.

## Accepted

- The absence of a build step, a test tree, and README prose is the current state, not a defect introduced by a change.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- The repository names no test command; the PR body records the exact command run and its exit code.
