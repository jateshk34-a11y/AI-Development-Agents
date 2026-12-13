# AI Development Team Agent — Backend

FastAPI service for the planner, developer, and reviewer workflow. It streams run progress to the Next.js frontend and stores completed runs in PostgreSQL.

## Local setup

Use Python 3.11+ and `uv`.

```bash
uv sync
cp .env.example .env
```

Set the required values in `.env`: `AUTHENTICATED_KEY`, `DATABASE_URL`, and `GROQ_API_KEY`. Keep the file private; `.env` is ignored by Git.

Start the API from this directory:

```bash
uv run fastapi dev main.py --port 8000
```

Open `http://localhost:8000/docs` for the API documentation. The `/docs` and `/openapi.json` routes are public; API routes require the `X-API-KEY` header to match `AUTHENTICATED_KEY`.

## API

- `POST /api/team/chat/stream` — start a run and receive server-sent progress events.
- `GET /api/team/runs/{id}` — retrieve a completed run.
- `GET /api/team/runs/{id}/download` — download the generated files as a ZIP.

The frontend proxy supplies the backend URL and API key server-side. Do not expose either value in browser code.
