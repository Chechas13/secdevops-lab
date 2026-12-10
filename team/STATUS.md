# STATUS.md: what is done, what is not

> Read it first; update it in the same commit or PR as your work. Tasks and owners: [TASKS.md](TASKS.md).
> Last updated: **2026-12-10, by Francisco** (S4–S7 in review in [PR #1](https://github.com/Chechas13/secdevops-lab/pull/1); both scans green).

## Progress

About **20%** of the planned work is done on `master` (S0, S1 of S0–S14, weighted by effort), about **50%** once
PR #1 (S4–S7) is merged. This is an estimate against our own plan: we have no brief in the repo to check it against.

| ID | Owner | State | Notes |
|---|---|---|---|
| S0 | André | Done | Gitleaks runs only as a pre-commit hook so far (S3 adds it to CI) |
| S1 | André | Done | 8 threats, 1 mitigated (HTTP bound to 127.0.0.1) |
| S2 | André | To do | |
| S3 | André | To do | |
| S4 | Francisco | In review | `sast.yml`: Semgrep 1.187.0 (image pinned by digest), SARIF to Security tab + artifact, green on PR #1. **HIGH: 2** (3 before S7), MEDIUM: 18 |
| S5 | Francisco | In review | `sca.yml`: Dependency-Check 12.2.2 (checksum verified; 13.0.0 breaks without an NVD key), HTML/SARIF/JSON artifact, NVD cache, green on PR #1. **CRITICAL: 9, HIGH: 54**. No `NVD_API_KEY` secret yet: first run took ~47 min |
| S6 | Francisco | In review | [findings/sast-sca.md](findings/sast-sca.md): every HIGH/CRITICAL has a decision. SCA: 6 real (runtime DoS, need upgrades), 32 accepted, 25 false positive |
| S7 | Francisco | In review | `routes/login.ts`: login query uses bound parameters; 5 SQLi API tests now assert 401; Semgrep alert #10 shows *Fixed*. Removes the Login Admin/Jim/Bender and Ephemeral Accountant challenges |
| S8 | Gonçalo | To do | |
| S9 | Gonçalo | To do | |
| S10 | Gonçalo | To do | |
| S11 | André | To do | Needs repo admin (André owns the repo) |
| S12 | André | To do | |
| S13 | All | To do | |
| S14 | All | To do | |

## Open questions

- **Q1**: What does the brief ask for, and when is the deadline? Paste the brief into `team/` so the plan can be checked against it.
- **Q2** (Francisco): add the `NVD_API_KEY` repo secret (free key from nvd.nist.gov, needs repo admin) so the SCA job is fast and not rate limited.
- **Q3** (Francisco): the 6 *Real* SCA findings (runtime DoS in `body-parser`, `compression`, `engine.io`, `ws`, `zod`) need dependency upgrades. Add a task before S11?
