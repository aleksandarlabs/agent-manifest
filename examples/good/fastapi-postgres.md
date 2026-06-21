# Example: Well-Crafted Manifest

This is an example of a good CLAUDE.md for a hypothetical FastAPI + PostgreSQL project.
Every line passes the 10-second rule: the agent cannot infer this from reading the code.

---

```markdown
# order-service

## Setup

Database must be running before the app starts. If you see "connection refused" errors,
it's almost always this:

    docker compose up -d db
    uv run alembic upgrade head

The app will NOT warn you about a missing database — it just hangs on first request.

## Commands

    uv run pytest                       # all tests
    uv run pytest tests/unit            # fast unit tests (~2s)
    uv run pytest tests/integration     # needs db running (~15s)
    uv run alembic revision --autogenerate -m "description"
    uv run uvicorn app.main:app --reload --port 8000

Do NOT use `pip` or `python -m pytest`. This project uses `uv` exclusively.

## Constraints

- `app/core/config.py` — the RATE_LIMIT_PER_MINUTE=100 is intentional for the free tier.
  Do not change it without discussing.
- `app/models/order.py` — the `status` field uses a string enum, not a DB enum.
  This is intentional for migration compatibility. Do not refactor to DB enum.
- Never expose `STRIPE_SECRET_KEY` or `DATABASE_URL` in logs or error responses.

## Environment

    DATABASE_URL=postgresql://user:pass@localhost:5432/orders  # required, no default
    STRIPE_SECRET_KEY=sk_test_...                              # required for payment tests
    ENVIRONMENT=development                                    # changes logging level + disables rate limiting

Without `ENVIRONMENT=development`, rate limiting is ON and you'll get 429s in tests.

## Notes

- The `/health` endpoint returns 200 even if the DB is down (by design — k8s liveness probe).
- Alembic migrations in `alembic/versions/` are manually ordered. Don't let autogenerate
  reorder them — it breaks rollbacks.
```

---

## Why this works

| Line | Why it's included |
|------|-------------------|
| `docker compose up -d db` | Agent might try to start the app without the DB — silent failure |
| `uv run` prefix | Agent would guess `python -m` or `pip` — wrong for this project |
| Rate limit = intentional | Looks like a bug to change, but it's a business constraint |
| String enum note | Agent would "helpfully" refactor to DB enum and break migrations |
| `ENVIRONMENT` behavior | Not documented in code — different behavior in dev vs prod |
| Health endpoint note | Agent might "fix" it to check DB — would break k8s probes |

**Total: 45 lines.** Well under the 150-line target. Every line earns its place.
