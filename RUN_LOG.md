# GitHub Actions Run Log

Fill this table with the real run links and timestamps after pushing to GitHub.

| Run | Branch | Result | Run URL | What changed |
|---|---|---|---|---|
| Baseline | main | Pending | Add Actions run URL | Initial tests and Docker build |
| Intentional failure | demo/intentional-test-failure | Pending | Add failed run URL | Temporarily changed expected `/health` response |
| Fixed run | demo/intentional-test-failure or main | Pending | Add passing run URL | Restored expected response to `ok` |

**Important:** Do not mark a run as passed or failed until GitHub Actions has actually executed it.
