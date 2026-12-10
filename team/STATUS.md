# STATUS.md: what is done, what is not

> Read it first; update it in the same commit as your work. Tasks and owners: [TASKS.md](TASKS.md).
> Last updated: **2026-12-10, by Francisco** (draft PR #1: S4–S7 done, both scans green).

## Exercise 1: about 70% done

All the hands-on parts are done (André, 2026-12-09). What is left is the written answers and the evidence (screenshots).

| ID | Owner | State | Notes |
|---|---|---|---|
| Setup, threat model, pre-commit, hello-world | André | Done | 10 threats with STRIDE type, severity and score; 1 mitigated |
| E1-01 structure table | Francisco | To do | |
| E1-02 localhost reflection | Francisco | To do | |
| E1-03 top-3 ranking + LLM comparison | Gonçalo | To do | Scores are already in the model: SQLi 25, secret pushed 20, vulnerable image 16 |
| E1-04 threat table | Gonçalo | To do | |
| E1-05 pre-commit keys | Francisco | To do | |
| E1-06 fake-secret test + screenshot | Gonçalo | To do | Needs `pre-commit install` on his machine |
| E1-07 bypass discussion | Francisco | To do | |
| E1-08 hello-world explanation + screenshot | André | To do | Run is green on GitHub (2026-12-09) |
| E1-09 screenshots | André | To do | |
| E1-10 assemble README | André | To do | After E1-01 to E1-09 |

## Exercise 2 (next week)

Not started officially. Francisco's [draft PR #1](https://github.com/Chechas13/secdevops-lab/pull/1) has S4–S7 ready;
it stays a draft until we check it against the Exercise 2 brief.

| ID | Owner | State | Notes |
|---|---|---|---|
| S4 SAST | Francisco | Done in PR #1 | `sast.yml`, Semgrep 1.187.0, green. **HIGH: 2** (3 before S7), MEDIUM: 18 |
| S5 SCA | Francisco | Done in PR #1 | `sca.yml`, Dependency-Check 12.2.2, green. **CRITICAL: 9, HIGH: 54**, MODERATE: 53, LOW: 6 |
| S6 triage | Francisco | Done in PR #1 | [findings/sast-sca.md](findings/sast-sca.md): every HIGH/CRITICAL has a decision. SCA: 6 real, 32 accepted, 25 false positive |
| S7 login SQLi | Francisco | Done in PR #1 | Bound parameters in `routes/login.ts`; Semgrep alert #10 *Fixed*. Removes 4 SQLi login challenges |

The SCA job now runs green without the `NVD_API_KEY` secret (slower NVD pace, first run ~47 min, NVD data cached
afterwards). André should still add the secret: it makes the job faster and avoids NVD rate limits.

## Open questions

- **Q1**: What is submitted for Exercise 1, and when?
- **Q2** (Francisco): the 6 *Real* SCA findings (runtime DoS in `body-parser`, `compression`, `engine.io`, `ws`, `zod`) need dependency upgrades. Add a task before the gates (S11)?
