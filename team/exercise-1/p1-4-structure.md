# P1.4: Repository structure

> Task E1-01, Francisco. Each role was checked by opening the folder or file in our fork.

| Folder / file | Role |
|---|---|
| `package.json` | Node.js project file: name and version (`juice-shop` 20.5.0), dependencies and npm scripts (`build`, `start` = `node build/app`, `test`, `lint`). `package-lock.json` pins the exact dependency versions. |
| `app.ts` / `server.ts` | Back-end entry point. `app.ts` checks the dependencies and calls `server.start()`. `server.ts` builds the Express app: middleware, about 180 route registrations, and the listener on port 3000. |
| `routes/` | Express route handlers, one file per feature (`login.ts`, `search.ts`, `basket.ts`, `fileUpload.ts`, ...). Most of the intentional vulnerabilities live here, e.g. the login SQL injection. |
| `models/` | Sequelize data models (`user.ts`, `product.ts`, `basket.ts`, ...). `models/index.ts` sets up the SQLite database `data/juiceshop.sqlite`. |
| `data/` | Data layer and seed data: `datacreator.ts` fills the database at startup, `mongodb.ts` holds the in-memory MarsDB (MongoDB-like) collections for reviews and orders, `static/` has the YAML seed files (`users.yml`, `challenges.yml`, `securityQuestions.yml`). |
| `frontend/` | The Angular single-page app the browser runs (`frontend/src/app`), with its own `package.json` and build. |
| `lib/` | Shared back-end code: `insecurity.ts` (JWT, hashing, auth helpers, written insecure on purpose), `logger.ts`, `challengeUtils.ts`, and `startup/` checks. |
| `config/` | YAML configuration profiles (`default.yml`, `ctf.yml`, `unsafe.yml`, ...): port, app name, which challenges are on. |
| `test/` | Automated tests: `server/` (unit), `api/` (API tests), `cypress/` (end-to-end), `smoke/`. |
| `Dockerfile` | Two-stage image build: a `node:24` stage runs `npm ci --omit=dev` and creates an SBOM, then a distroless `nodejs24` image runs the app as non-root user 65532 and exposes port 3000. |
| `docker-compose.yml` | Ours (P1.5). Runs the `bkimminich/juice-shop:latest` image as container `juice_shop`, published only on `127.0.0.1:3000`. |
| `.github/workflows/` | GitHub Actions workflows. Upstream workflows were removed in our fork; it has only our `hello-world.yml` (P4). |
| `.pre-commit-config.yaml` | Ours (P3). Pre-commit configuration that runs the Gitleaks hook (v8.28.0) before every commit. |
| `ThreatDragonModels/` | Ours (P2). The Threat Dragon model `juice-shop-secure-pipeline.json` and its diagram `juice-shop-dfd.png`. |

Also worth knowing from a security point of view: `ftp/` (served with a directory listing at `/ftp`, some files
"leaked" on purpose), `encryptionkeys/` (`jwt.pub`, `premium.key`, committed on purpose for challenges) and `team/` (our own planning files).
