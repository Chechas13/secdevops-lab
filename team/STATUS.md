# STATUS.md: what is done, what is not

> Read it first; update it in the same commit as your work. Tasks and owners: [TASKS.md](TASKS.md).
> Last updated: **2026-12-10, by Francisco** (E1-01, E1-02, E1-05, E1-07 written).

## Exercise 1: about 70% done

All the hands-on parts are done (André, 2026-12-09). What is left is the written answers and the evidence (screenshots).

| ID | Owner | State | Notes |
|---|---|---|---|
| Setup, threat model, pre-commit, hello-world | André | Done | 10 threats with STRIDE type, severity and score; 1 mitigated |
| E1-01 structure table | Francisco | Done | `exercise-1/p1-4-structure.md`, 14 rows |
| E1-02 localhost reflection | Francisco | Done | `exercise-1/p1-6-localhost.md` |
| E1-03 top-3 ranking + LLM comparison | Gonçalo | To do | Scores are already in the model: SQLi 25, secret pushed 20, vulnerable image 16 |
| E1-04 threat table | Gonçalo | To do | |
| E1-05 pre-commit keys | Francisco | Done | `exercise-1/p3-3-keys.md` |
| E1-06 fake-secret test + screenshot | Gonçalo | To do | Needs `pre-commit install` on his machine |
| E1-07 bypass discussion | Francisco | Done | `exercise-1/p3-6-bypass.md`; server-side control = S3 + push protection + branch protection |
| E1-08 hello-world explanation + screenshot | André | To do | Run is green on GitHub (2026-12-09) |
| E1-09 screenshots | André | To do | |
| E1-10 assemble README | André | To do | After E1-01 to E1-09 |

## Exercise 2 (next week)

Not started officially. Francisco's draft PR #1 has Semgrep (green), the login SQLi fix and Dependency-Check
(fails without the `NVD_API_KEY` secret: NVD rate-limits the runner; Francisco has a key, André must add the secret).

## Open questions

- **Q1**: What is submitted for Exercise 1, and when?
