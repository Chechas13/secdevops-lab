# S6: Triage of the SAST (S4) and SCA (S5) findings

> Owner: Francisco. Written 2026-12-10. Tasks: [TASKS.md](../TASKS.md), progress: [STATUS.md](../STATUS.md).
> Sources: workflow runs on PR [#1](https://github.com/Chechas13/secdevops-lab/pull/1)
> (`sast.yml` → artifact `semgrep-report`, `sca.yml` → artifact `dependency-check-report`)
> and the repository's Security tab (code scanning, categories `semgrep` and `dependency-check`).

**Decisions:** **Real** = the finding is a true vulnerability in code we ship. **False positive** = the
tool is wrong for this code. **Accepted** = real, but we keep it on purpose for now, with the reason.

Juice Shop is a deliberately vulnerable training app: most real findings are its hacking challenges.
We accept those for now (the app is only bound to 127.0.0.1, see S0/S1) and fix one per track to show the
pipeline catching and closing a finding (S7 here, S10 for headers). S11 turns the gates on against
*new* HIGH/CRITICAL findings, so the accepted ones below become the baseline.

## SAST: Semgrep

Semgrep 1.187.0, rulesets `p/javascript`, `p/typescript`, `p/nodejs`, `p/owasp-top-ten`.
`data/static/codefixes/` is excluded (alternative code snippets shown to players, not app code) and
Semgrep's default ignore list skips `test/`.
Semgrep has no CVSS; we map its `ERROR` severity to **HIGH** and `WARNING` to MEDIUM.

| | Before S7 | After S7 |
|---|---|---|
| Total findings | 21 | 20 |
| HIGH (`ERROR`) | 3 | **2** |
| MEDIUM (`WARNING`) | 18 | 18 |

### HIGH findings (every one has a decision)

| # | Location | Rule | Decision | Reason |
|---|---|---|---|---|
| 1 | `routes/login.ts:34` | `express-sequelize-injection` | Real, **fixed (S7)** | Email/password were concatenated into the SQL; now bound parameters. Code-scanning alert #10 is *Fixed* on the PR |
| 2 | `routes/search.ts:23` | `express-sequelize-injection` | Accepted | Real UNION SQL injection via `q`; it is the "Database Schema" / "User Credentials" challenges. Same fix as S7 if we choose to remove it |
| 3 | `routes/userProfile.ts:65` | `code-string-concat` (`eval`) | Accepted | Real: a username `#{...}` is passed to `eval` (SSTI → RCE challenge). Highest risk of the list; first candidate to fix after the lab |

### MEDIUM findings (summary, not required by S6)

| Location | Rule | Decision | Reason |
|---|---|---|---|
| `.github/workflows/hello-world.yml:7,9,18` | `github-actions-mutable-action-tag` | Real | Actions not pinned to a SHA; S2 (André) pins or deletes this file |
| `lib/insecurity.ts:54` | `hardcoded-jwt-secret` | Accepted | Real: the RSA private key that signs JWTs is in the source (JWT forging challenges) |
| `routes/redirect.ts:18` | `express-open-redirect` | Accepted | Real: allow-list check by substring (open-redirect challenge) |
| `routes/fileServer.ts:32` | `express-res-sendfile` | Accepted | Real: extension allow-list bypassed with a poison null byte (challenge) |
| `routes/keyServer.ts:14`, `logfileServer.ts:14`, `quarantineServer.ts:14` | `express-res-sendfile` | False positive | Name with `/` is rejected and the path is resolved inside a fixed folder; exposure of those folders is covered by the directory-listing row |
| `server.ts:271,292,296,300,304` | `express-check-directory-listing` | Accepted | Real: `/ftp`, `/encryptionkeys`, `/support/logs` listings are intentional (challenges) |
| `terraform/networking.tf:18,160` and `infrastructure/terraform/networking.tf:18,160` | `aws-subnet-has-public-ip-address`, `insecure-load-balancer-tls-version` | Accepted | Upstream sample IaC that we do not deploy; out of scope for this pipeline |

## SCA: OWASP Dependency-Check

Dependency-Check 12.2.2 on `package-lock.json` and `frontend/package-lock.json` (Node Package and
Node Audit analyzers; OSS Index is off because it now needs an account). Run
[48528179210](https://github.com/Chechas13/secdevops-lab/actions/runs/48528179210) on PR #1, 2026-12-10.

| Severity | Advisories |
|---|---|
| CRITICAL | **9** |
| HIGH | **54** |
| MODERATE | 53 |
| LOW | 6 |
| Total | 122 (in 41 package versions) |

Decisions for the 63 HIGH/CRITICAL advisories (27 package versions):

| Decision | Advisories | Meaning here |
|---|---|---|
| Real | 6 | Shipped, reachable at runtime: upgrade (follow-up, see below) |
| Accepted | 32 | Applies, kept on purpose: Juice Shop challenge, install/build-time only, or waiting for an upstream fix |
| False positive | 25 | Does not apply to how we ship it: dev/build-only, browser bundle without the Node code, Windows-only, or the vulnerable option is not used |

| Package (lock file) | CRIT | HIGH | Decision | Reason | Advisories (CRITICAL / HIGH) |
|---|---|---|---|---|---|
| `jsonwebtoken:0.4.0` (root) | 1 | 1 | Accepted | Runtime; deliberately old for the JWT forging challenges (unsigned / HS256-with-public-key tokens) | GHSA-c7hr-j4mj-j2w6 / GHSA-8cf7-32gw-wr33 |
| `lodash:2.4.2` (root) | 1 | 2 | Accepted | Only inside `sanitize-html` 1.4.2; goes away with it | GHSA-jf85-cpcp-j695 / GHSA-35jh-r3h4-6jhm, GHSA-4xc9-xhrj-v574 |
| `marsdb:0.6.11` (root) | 1 |  | Accepted | Runtime (`data/mongodb.ts`); no fixed version exists. It is the NoSQL injection challenges | GHSA-5mrr-rgp6-x4gr |
| `proxy-addr:2.0.7` (root) | 1 |  | Accepted | Runtime (Express). The app sets `trust proxy` to trust every hop anyway (client-IP challenges); revisit if deployed behind a real proxy | GHSA-jqcg-44mw-7w3h |
| `cross-spawn:7.0.6` (frontend) | 1 | 2 | False positive | Frontend dev tool (ESLint); all advisories are Windows-only and CI builds on Linux | GHSA-ghv9-86vm-4v8m / GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f |
| `crypto-js:3.3.0` (root) | 2 |  | False positive | Pulled by `pdfkit` only for PDF encryption, which order PDFs do not use; our tokens use Node `crypto` | GHSA-rg76-677x-56q9, GHSA-xwcq-pm8m-c4vf |
| `handlebars:4.7.9` (root) | 2 |  | False positive | Used by `hbs` to render our own server templates; the advisories need attacker-supplied templates or ASTs, which we never compile | GHSA-8r5x-fm3f-whwj, GHSA-p8wg-vrv2-v86f |
| `body-parser:1.20.6` (root) |  | 1 | Real | Runtime: one request can crash the server (DoS). Upgrade Express/body-parser to the fixed release | GHSA-27r3-jxmh-p828 |
| `compression:1.8.1` (root) |  | 1 | Real | Runtime middleware: DoS fixed in 1.8.2. Upgrade | GHSA-vc2v-76pw-4v95 |
| `engine.io:6.6.11` (root) |  | 2 | Real | Runtime (Socket.IO server): unauthenticated DoS. Upgrade socket.io/engine.io | GHSA-c8pq-854x-25q2, GHSA-v775-f652-7rv6 |
| `ws:8.21.0` (root) |  | 1 | Real | Runtime (Socket.IO server transport): ping-flood DoS. Upgrade with engine.io | GHSA-37g9-w4hg-h9qr |
| `zod:4.4.3` (root) |  | 1 | Real | Runtime: validates chatbot tool input, which is user-influenced. Low impact (resource use); upgrade | GHSA-mrhx-c7xc-m3w5 |
| `@cyclonedx/cyclonedx-npm:4.2.1` (root) |  | 2 | Accepted | Dev tool that writes the SBOM at build time on our own repo; no untrusted input | GHSA-q69g-4hcv-6jg4, GHSA-v75r-vx73-82pj |
| `@fastify/busboy:2.1.1` (root) |  | 1 | Accepted | Only inside `undici` (multipart parsing of responses from our LLM provider); goes away with the `undici` upgrade | GHSA-x8mw-p69m-v3mx |
| `express-jwt:0.1.3` (root) |  | 1 | Accepted | Runtime; deliberately old ("Vulnerable Library" and JWT challenges) | GHSA-6g6m-m6h5-w9gf |
| `jws:0.2.6` (root) |  | 2 | Accepted | Pulled by `jsonwebtoken` 0.4.0 / `express-jwt` 0.1.3; same JWT challenges | GHSA-869p-cjfg-cm3x, GHSA-gjcw-v447-2w7q |
| `sanitize-html:1.4.2` (root) |  | 1 | Accepted | Runtime; deliberately old for the persisted XSS challenge ("Vulnerable Library") | GHSA-cgfm-xwp7-2cvr |
| `tar:6.2.1` (root) |  | 13 | Accepted | Install-time only (`sqlite3` prebuilt download); never extracts user archives at runtime | GHSA-343g-5v7x-x325, GHSA-5qxq-cgm8-6j7r, GHSA-7c32-79xj-j3jp, GHSA-9239-v992-p74f, GHSA-9hmx-4f52-v64x, GHSA-ffhw-4r4q-5cwv, GHSA-gvrf-jx37-rjv5, GHSA-hqgx-p3r3-2cfg, GHSA-mhqm-9wj8-w7r4, GHSA-mpg7-vg3p-wc3m, GHSA-qv2w-fc3h-pm27, GHSA-wpwg-r92p-fjjh, GHSA-xm6h-2993-3ch9 |
| `undici:5.29.0` (root) |  | 5 | Accepted | Runtime via `ai` (chatbot) as an HTTP client to the LLM provider we configure; the bugs need a hostile server or WebSocket use. Upgrade when `ai` bumps it | GHSA-2m5v-pch6-74hx, GHSA-qrxm-fqhp-jwvm, GHSA-v9p9-hfj2-hcw8, GHSA-vrm6-8vpv-qv8q, GHSA-vxpw-j846-p89q |
| `basic-ftp:5.3.1` (root) |  | 1 | False positive | Pulled by `proxy-agent` for `ftp://` proxy URLs; the app never connects to an FTP server | GHSA-c475-qrg2-pj4r |
| `brace-expansion:2.1.4` (root) |  | 2 | False positive | Dev/optional only (`node-gyp` → `glob`), not in the production image | GHSA-6j4f-fj2g-mc7p, GHSA-qhr7-859c-m2p7 |
| `js-yaml:4.3.0` (root) |  | 2 | False positive | Dev only (`@cyclonedx/cyclonedx-npm`); the app itself uses js-yaml 3.15.0, not flagged | GHSA-2883-xcg3-v3hh, GHSA-5p4m-2wfm-xmqj |
| `multer:2.4.0` (root) |  | 1 | False positive | The crash needs an async `fileFilter`; our uploads (`server.ts`) do not use `fileFilter` | GHSA-q7qp-rjg7-q26m |
| `tar:7.5.22` (root) |  | 9 | False positive | Dev/optional only (`node-gyp`), not installed in the production image | GHSA-25mm-r35j-6hgm, GHSA-3wwj-8j6r-q339, GHSA-4pf9-5fpx-xmr6, GHSA-6wwr-g865-f46r, GHSA-72fp-85cc-g945, GHSA-98v3-7xjr-fg83, GHSA-jmj2-9c5q-vw73, GHSA-ph3c-p786-j4rp, GHSA-rgjp-p5j7-w36x |
| `vite:8.3.0` (frontend) |  | 1 | False positive | Frontend build/dev server only (`ng serve`); not part of the built app | GHSA-587h-7wmj-h5pm |
| `ws:8.18.0` (frontend) |  | 1 | False positive | Frontend (`ethers`): the browser bundle uses the native WebSocket, the Node `ws` code is not shipped | GHSA-96hv-2xvq-fx4p |
| `ws:8.21.3` (frontend) |  | 1 | False positive | Frontend (`socket.io-client`): same as above, Node-only code not in the browser bundle | GHSA-37g9-w4hg-h9qr |

**Follow-up (not in S4–S7):** the 6 *Real* advisories are DoS bugs in runtime packages (`body-parser`,
`compression`, `engine.io`, `ws` 8.21.0, `zod`). They need dependency upgrades; worth a task before S11
so the SCA gate does not start with known real findings.

## Side effects of the S7 fix

- **Juice Shop challenges removed:** fixing the login query makes these challenges unsolvable in our fork:
  *Login Admin*, *Login Jim*, *Login Bender* and *Ephemeral Accountant* (all solved by SQL injection on the
  login email field). The coding-challenge snippets for them still load (markers kept in `routes/login.ts`).
- **Tests:** the 5 API tests in `test/api/login.test.ts` that logged in by SQL injection now assert
  the attack is rejected (HTTP 401, no token); they are the regression test for S7. Local run:
  `npm run test:api` → 587 tests, 581 pass, 0 fail, 6 skipped.
- **Not updated:** the Cypress E2E specs in `test/cypress/e2e/login.spec.ts` that solve those 4 challenges
  will now fail. E2E is not part of our pipeline; update or remove them if we add an E2E job.
