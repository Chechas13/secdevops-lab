# STATUS.md: what is done, what is not

> Read it first; update it in the same commit or PR as your work. Tasks and owners: [TASKS.md](TASKS.md).
> Last updated: **2026-12-10, by Francisco** (S4 SAST and S5 SCA workflows added, first runs pending).

## Progress

About **20%** of the planned work is done (S0, S1 of S0–S14, weighted by effort). This is an estimate against
our own plan: we have no brief in the repo to check it against.

| ID | Owner | State | Notes |
|---|---|---|---|
| S0 | André | Done | Gitleaks runs only as a pre-commit hook so far (S3 adds it to CI) |
| S1 | André | Done | 8 threats, 1 mitigated (HTTP bound to 127.0.0.1) |
| S2 | André | To do | |
| S3 | André | To do | |
| S4 | Francisco | In progress | `sast.yml`: Semgrep 1.187.0 (image pinned by digest), SARIF to Security tab + artifact |
| S5 | Francisco | In progress | `sca.yml`: Dependency-Check 12.2.2 (checksum verified; 13.0.0 breaks without an NVD key), HTML/SARIF/JSON artifact, NVD cache; optional `NVD_API_KEY` secret |
| S6 | Francisco | To do | |
| S7 | Francisco | In review | `routes/login.ts`: login query uses bound parameters; 5 SQLi API tests now assert 401. Removes the Login Admin/Jim/Bender and Ephemeral Accountant challenges |
| S8 | Gonçalo | To do | |
| S9 | Gonçalo | To do | |
| S10 | Gonçalo | To do | |
| S11 | André | To do | Needs repo admin (André owns the repo) |
| S12 | André | To do | |
| S13 | All | To do | |
| S14 | All | To do | |

## Open questions

- **Q1**: What does the brief ask for, and when is the deadline? Paste the brief into `team/` so the plan can be checked against it.
