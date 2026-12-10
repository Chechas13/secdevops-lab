# TASKS.md: Juice Shop Secure Pipeline

> Team: **André Cardoso** (`Chechas13`), **Francisco Loureiro** (`FranciscoPLoureiro`), **Gonçalo Borges** (`goncaloborgess`).
> Written on **Thursday 2026-12-10** by Francisco (with Claude). Progress goes in [STATUS.md](STATUS.md).
> **No assignment brief is in this repo.** The scope below comes from the mitigations in our threat model
> ([ThreatDragonModels/juice-shop-secure-pipeline.json](../ThreatDragonModels/juice-shop-secure-pipeline.json)).
> If the brief asks for something that is not here, add a task, give it an owner and say so in STATUS.md.

---

## Rules

- **One workflow file per track**, so we never edit the same file at the same time:
  `secrets.yml` (André), `sast.yml` and `sca.yml` (Francisco), `container.yml` and `dast.yml` (Gonçalo).
- Every action is **pinned to a full commit SHA** with the version in a comment
  (`uses: actions/checkout@<sha> # v4.2.2`), and every workflow starts with `permissions: contents: read`
  and adds only what it needs (convention set by S2).
- Scanners **report first, block later**: a new scan job starts with the gate off (it uploads the report),
  and the gate is turned on in S11 once the findings are triaged.
- Work on a branch and open a PR to `master`; update [STATUS.md](STATUS.md) in the same PR.
- Reports go to the run as artifacts and, where the tool supports SARIF, to the Security tab.

## Tasks

Est. is a rough effort in hours.

| ID | Task | Owner | Est. | Depends on | Done when |
|---|---|---|---|---|---|
| S0 | Fork, remove upstream workflows, `docker-compose.yml` on 127.0.0.1, Gitleaks pre-commit hook, hello-world workflow | André | — | — | **Done** (2026-12-09) |
| S1 | Threat model and DFD in Threat Dragon | André | — | — | **Done** (2026-12-09) |
| S2 | **Pipeline hardening**: pin every action to a SHA, least-privilege `permissions:`, write the convention in this file's Rules; replace or delete `hello-world.yml` | André | 1 | — | No `uses:` without a SHA; every workflow has `permissions:` |
| S3 | **Secrets in CI**: Gitleaks on push and PR (full history on the first run) in `secrets.yml` | André | 1 | — | Run is green on `master`; a test branch with a fake key fails the job |
| S4 | **SAST**: Semgrep in `sast.yml` (rulesets `p/javascript`, `p/typescript`, `p/nodejs`, `p/owasp-top-ten`), SARIF uploaded | Francisco | 2 | — | Job runs on push and PR; findings visible in the Security tab |
| S5 | **SCA**: OWASP Dependency-Check in `sca.yml` (HTML + SARIF report, NVD data cached) | Francisco | 2 | — | Report artifact on the run; count of HIGH/CRITICAL noted in STATUS.md |
| S6 | **Triage of S4 and S5**: table of the main findings (real / false positive / accepted), in `team/findings/sast-sca.md` | Francisco | 2 | S4, S5 | Every HIGH/CRITICAL has a decision |
| S7 | **Fix one SAST finding in the code**: SQL injection on login (parameterized query), with a test, and show that Semgrep no longer flags it | Francisco | 2 | S4 | PR merged; Semgrep finding closed |
| S8 | **Container**: pin the image version in `docker-compose.yml` (no `latest`), add CPU/memory limits; Trivy scan of the image and of the repo files (`fs`, `config`) in `container.yml` | Gonçalo | 2 | — | Trivy report on the run; compose has a fixed tag and limits |
| S9 | **DAST**: OWASP ZAP baseline scan against Juice Shop started in the job (`dast.yml`) | Gonçalo | 2 | S8 | ZAP report artifact; main alerts noted in STATUS.md |
| S10 | **Fix one header finding**: add a Content-Security-Policy header (XSS threat) and show the ZAP alert change | Gonçalo | 1 | S9 | PR merged; ZAP rerun shows the change |
| S11 | **Security gates**: turn the gates on (fail on new HIGH/CRITICAL), branch protection on `master` requiring the scan checks | André | 1 | S3–S9 | A PR with a known-bad change is blocked |
| S12 | **Update the threat model**: set each threat to Mitigated/Open with the control that covers it; export a new DFD PNG | André | 1 | S2–S10 | Every threat has a status and a pointer to its job or fix |
| S13 | **Documentation**: `team/PIPELINE.md` with the pipeline diagram, what each job does and why; each owner writes the section of their own track | All (André integrates) | 2 | S2–S10 | One section per track, screenshots of green and red runs |
| S14 | **Final check**: fresh clone, every workflow green, links in docs work | All | 1 | S11–S13 | Checklist in STATUS.md ticked |

## Load per person

| Person | Tasks | Est. (h) |
|---|---|---|
| André | S2, S3, S11, S12, integrate S13 | ~6 (plus S0, S1 already done) |
| Francisco | S4, S5, S6, S7, own section of S13 | ~9 |
| Gonçalo | S8, S9, S10, own section of S13 | ~6 |
