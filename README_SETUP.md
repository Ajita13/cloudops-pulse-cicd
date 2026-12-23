# Task 4 setup notes

This folder is the Task 4 CI/CD addition for the CloudOps Pulse Task 3 application.

Copy/merge these items into the root of your Task 3 repository:
- `.github/workflows/ci.yml`
- `tests/test_app.py`
- updated `requirements.txt`
- updated `README.md`
- `RUN_LOG.md`
- `.gitignore` and `.env.example` if not already present.

Keep the Task 3 `app/`, `Dockerfile`, `docker-compose.yml`, and `.dockerignore` files in the same repository root. The workflow expects `requirements.txt`, `Dockerfile`, and `app/` at the root.

The workflow runs tests against its own temporary PostgreSQL service. It does not need your local `.env` file and does not publish an image.
