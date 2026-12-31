# cc2lean-runs-dec26

A second place to run CC2Lean development proof rows on GitHub's hosted runners (December 2026). It mirrors the branch `cc2lean-dev-kit` of [ANRGUSC/formal-verification](https://github.com/ANRGUSC/formal-verification/tree/cc2lean-dev-kit): the frozen development contracts (50 functions, D01 to D50), third-party notices, and the workflow that runs a requested tool commit under the scorecard limits (2 cores, 6 GB, 300 s per function).

- `cc2lean-dev-kit`: the kit and the workflow. A pushed file under `requests/` starts a run.
- `cc2lean-dev-results`: the rows each run produced, written by the workflow.

Only development data is here. The held-out half of the cohort is not in this repository.
