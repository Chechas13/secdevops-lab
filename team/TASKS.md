# TASKS.md: Juice Shop Secure Pipeline (LES2026, Tutorial 10)

> Team: **André Cardoso** (`Chechas13`), **Francisco Loureiro** (`FranciscoPLoureiro`), **Gonçalo Borges** (`goncaloborgess`).
> Rewritten on **Thursday 2026-12-10** by Francisco, after reading the brief
> *Tutorial 10 – DevSecOps Pipeline, Exercise 1 – Plan and Protect*. Progress goes in [STATUS.md](STATUS.md).
> **Exercise 1** (now) = threat model + protect the developer workstation + first workflow.
> **Exercise 2** (next week) = automate security scanning. Its tasks below are a guess until its brief is out.

---

## Rules

- Every written answer goes in its **own file** in [exercise-1/](exercise-1/), so nobody edits the same file at the same time.
  André assembles them into `exercise-1/README.md` (E1-10).
- Screenshots go in `exercise-1/img/` with the task ID in the name (`E1-06-gitleaks-blocked.png`).
- Never commit `threat-dragon/config.env` or a real secret. The fake secret of E1-06 is never committed.
- Update [STATUS.md](STATUS.md) in the same commit as your work.
- **The repo is public and shared with the teacher: keep the Actions tab clean.** Do not debug a workflow by pushing again and again here.
  Test it first locally with [`act`](https://github.com/nektos/act) or on a private copy of the repo, and push only a version that works.
  If a trial run fails anyway, delete it (`gh run delete <id> -R Chechas13/secdevops-lab`) once the fix is green.
  A scanner job that *finds* vulnerabilities is not a failure: it reports and stays green until the gates are on (S11).

## Exercise 1: Plan and Protect

| ID | Brief | Task | Owner | File | State |
|---|---|---|---|---|---|
| — | P1.1–1.3, 1.5 | Tools, clone, own repo, `docker-compose.yml` on 127.0.0.1, app running | André | `docker-compose.yml` | **Done** |
| — | P2.1–2.6, 2.8 | Threat Dragon model, DFD with 3 trust boundaries, 10 threats (STRIDE type, severity, score), mitigations, JSON + PNG export | André | `ThreatDragonModels/` | **Done** |
| — | P3.1–3.2, 3.4 | `.pre-commit-config.yaml` with Gitleaks v8.28.0, hook installed, test commit | André | `.pre-commit-config.yaml` | **Done** |
| — | P4 | `hello-world.yml` (hello → report via artifact), green on GitHub | André | `.github/workflows/hello-world.yml` | **Done** |
| E1-01 | P1.4 | Table of at least 8 top-level folders/files and their role | Francisco | `exercise-1/p1-4-structure.md` | **Done** |
| E1-02 | P1.6 | Reflection (3 lines): why bind to localhost | Francisco | `exercise-1/p1-6-localhost.md` | **Done** |
| E1-03 | P2.7 | Top 3 threats with Risk = Likelihood × Impact (use the scores already in the model); ask an LLM to rank them; compare both rankings | Gonçalo | `exercise-1/p2-7-ranking.md` | To do |
| E1-04 | P2.5–2.6 | Threat table for the write-up: component, STRIDE, description, mitigation (from the model JSON) | Gonçalo | `exercise-1/p2-threats.md` | To do |
| E1-05 | P3.3 | Explain every key (`repos`, `repo`, `rev`, `hooks`, `id`) and why `rev` is pinned | Francisco | `exercise-1/p3-3-keys.md` | **Done** |
| E1-06 | P3.5 | Fake-secret test: create `test-secret.txt`, try to commit, **screenshot the blocked commit**, note which rule fired (if nothing fires, change the value and record that), then `git rm --cached` and delete it | Gonçalo | `exercise-1/p3-5-fake-secret.md` + `img/` | To do |
| E1-07 | P3.6 | Discussion: two ways the hook is bypassed or missed, and the server-side control we add | Francisco | `exercise-1/p3-6-bypass.md` | **Done** |
| E1-08 | P4 | Explain the workflow (trigger, two jobs, `needs`, artifact) + **screenshot of the green run** | André | `exercise-1/p4-hello-world.md` + `img/` | To do |
| E1-09 | P1.5, P2 | Screenshots: Juice Shop at `localhost:3000`, `docker compose ps`, Threat Dragon diagram | André | `exercise-1/img/` | To do |
| E1-10 | all | Assemble `exercise-1/README.md` from the files above, check every brief item is answered | André | `exercise-1/README.md` | To do |

**Open question Q1:** what is submitted for Exercise 1 and when (repo link, PDF, Inforestudante)? The brief does not say.

## Exercise 2: Automate security scanning (provisional)

The threat model already names the controls we planned. **Do not start these before the Exercise 2 brief is out**,
except Francisco's draft PR #1 (Semgrep, Dependency-Check, login SQLi fix), which stays a draft until we check it against the brief.
When the brief is out, redo the split.

| ID | Task | Owner (provisional) |
|---|---|---|
| S2 | Pin actions to SHAs, least-privilege `permissions:` | André |
| S3 | Gitleaks in CI (server-side control for P3.6) | André |
| S4 | SAST: Semgrep | Francisco (draft PR #1) |
| S5 | SCA: OWASP Dependency-Check (needs secret `NVD_API_KEY`, added by André) | Francisco (draft PR #1) |
| S6 | Triage of SAST and SCA findings | Francisco |
| S7 | Fix the login SQL injection | Francisco (draft PR #1) |
| S8 | Pin image version, container limits, Trivy | Gonçalo |
| S9 | DAST: OWASP ZAP baseline | Gonçalo |
| S10 | CSP header fix | Gonçalo |
| S11 | Security gates and branch protection | André |
| S12 | Update threat model statuses | André |
| S13 | Pipeline documentation | All |
