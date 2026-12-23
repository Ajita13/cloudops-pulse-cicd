# CloudOps Pulse — CI/CD with GitHub Actions

**Python Flask · PostgreSQL · Docker · GitHub Actions**

CloudOps Pulse is a containerised operations dashboard. This repository adds automated quality checks and Docker image building with GitHub Actions.

## CI status

Add your repository owner/name to the badge URL after creating the public GitHub repository:

```markdown
![CI](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY/actions/workflows/ci.yml/badge.svg)
```

## What the pipeline does

The workflow is `.github/workflows/ci.yml`. It runs on every push, pull request and manual dispatch.

1. **Checkout:** downloads the repository source into the GitHub-hosted runner.
2. **Set up Python:** installs the selected Python 3.12 runtime and caches pip dependencies.
3. **Install dependencies:** installs Flask, Gunicorn, Psycopg and pytest.
4. **Start PostgreSQL service:** provides a temporary database for integration tests and waits for its health check.
5. **Run tests:** executes the automated pytest suite. A failed test makes the job fail.
6. **Set up Buildx:** prepares Docker's build engine.
7. **Build Docker image:** builds the application image to verify the Dockerfile and build context. The image is not pushed to a registry.

## CI and CD in this project

- **Continuous Integration (CI):** every code push and pull request automatically installs dependencies, tests the Flask endpoints against PostgreSQL and builds the Docker image. This helps catch defects before merging.
- **Continuous Delivery (CD):** means keeping a tested change ready for release. This project currently builds the image but does not deploy it automatically.
- **Continuous Deployment:** would automatically release every passing change to a live environment. That is not enabled in this student project.

## Run locally

```powershell
Copy-Item .env.example .env
```

Edit `.env` and set a local password, then run:

```bash
docker compose up --build -d
docker compose ps
pytest -v
```

Open `http://localhost:8080` and verify `http://localhost:8080/health` returns `ok`.

## Test evidence

Add genuine screenshots from your GitHub Actions runs to `screenshots/`:

- `ci-passing.png` — successful run on the main branch.
- `ci-failing.png` — intentionally failing test run on a separate branch.

Then embed them:

```markdown
![Passing GitHub Actions run](screenshots/ci-passing.png)
![Intentional failing run](screenshots/ci-failing.png)
```

Do not create or claim screenshots until the corresponding GitHub runs actually happened.

## Break-it-then-fix-it exercise

1. Push this project to a public GitHub repository and wait for the main-branch workflow to pass.
2. Create a branch: `git switch -c demo/intentional-test-failure`.
3. Temporarily change the expected health response in `tests/test_app.py` from `"ok"` to `"not-ok"`.
4. Commit and push the branch:

```bash
git add tests/test_app.py
git commit -m "test: demonstrate a failing CI run"
git push -u origin demo/intentional-test-failure
```

5. Open the repository's **Actions** tab and capture the failed run screenshot.
6. Fix the expectation back to `"ok"`, commit and push:

```bash
git add tests/test_app.py
git commit -m "fix: restore correct health endpoint expectation"
git push
```

7. Capture the successful run. Merge the corrected branch through a pull request or restore the fix on main. Confirm the latest main run is green.

## Security

- The workflow uses a temporary CI-only database password for its isolated PostgreSQL service; it is not a production credential.
- Do not commit `.env`, real passwords, API keys or private keys.
- If deployment or registry publishing is added later, store credentials in GitHub repository **Settings → Secrets and variables → Actions**. Never hard-code them in workflow YAML.

## Submission checklist

- [ ] Public GitHub repository.
- [ ] `.github/workflows/ci.yml` committed.
- [ ] At least three automated tests.
- [ ] Latest main-branch Actions run is green.
- [ ] Status badge updated with the real repository path.
- [ ] Screenshot of a real failed run.
- [ ] Screenshot of a real passing run.
- [ ] README explains CI and CD and each workflow step.
- [ ] No `.env` or real credentials committed.
