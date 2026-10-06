# flaky-detector

Finds the tests in your CI that pass and fail on the same code, and alerts your team the moment one goes flaky.

[![PyPI](https://img.shields.io/pypi/v/flaky-detector-cli?label=flaky-detector-cli)](https://pypi.org/project/flaky-detector-cli/)

**[Live demo](https://flaky-detector.vercel.app/p/demo-seed)** · **[API docs](https://flaky-detector-api.onrender.com/api/docs/)** · **[Real CI example](https://github.com/Shreya-724/flaky-demo)**

> Free-tier hosting: the first dashboard request after a quiet spell can take about a minute to wake the server.

![Dashboard](docs/overview.png)

## How it works

Your CI uploads a JUnit XML report after each run. flaky-detector scores every test against its last 30 days of history. The strongest signal is a test that both passed and failed on the **same commit**; flip rate and failure rate add to it. A test that fails every time is reported as broken, not flaky. The formula and its weights are documented at the top of [`backend/detector/scoring.py`](backend/detector/scoring.py).

## Features

- Ranked dashboard with per-test history and failure messages grouped by pattern
- Quarantine a flaky test and copy a ready `@pytest.mark.skip` snippet
- Slack or email alert the moment a test first turns flaky
- Embeddable SVG status badge for your README
- Accounts, public or private projects, rotatable CI tokens
- Interactive OpenAPI docs, and a zero-dependency CLI: `pip install flaky-detector-cli`

## Architecture

```mermaid
flowchart LR
    subgraph CI["GitHub Actions - your CI"]
        direction TB
        T["pytest --junitxml=report.xml"] --> U["curl or flaky-detector submit"]
    end

    subgraph VERCEL["Vercel - free"]
        SPA["React SPA<br/>dashboard, auth, settings"]
    end

    subgraph RENDER["Render - free web service"]
        direction TB
        ING["POST /api/ingest/<br/>project-token auth"]
        READ["GET /api/projects/:slug/...<br/>public read API"]
        AUTH["/api/auth/...<br/>JWT, owner-only"]
        SCORE["scoring and error grouping"]
        ING --> SCORE
    end

    DB[("Neon Postgres")]
    NOTIFY["Slack webhook or SMTP"]
    CRON["Scheduled workflow<br/>refreshes demo-seed daily"]

    U -->|"JUnit XML + run metadata"| ING
    SPA -->|"JSON over HTTPS"| READ
    SPA -->|"JWT"| AUTH
    SCORE --> DB
    READ --> DB
    AUTH --> DB
    SCORE -.->|"test just turned flaky"| NOTIFY
    CRON --> DB
```

## Tech stack

- **Backend:** Python 3.11, Django 5.2, Django REST Framework, SimpleJWT, drf-spectacular
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Recharts
- **Data and hosting:** PostgreSQL on Neon, Render (API), Vercel (frontend), all free tiers
- **Testing and CI:** pytest (90 backend tests), GitHub Actions

## Run locally

```bash
git clone https://github.com/Shreya-724/flaky-detector.git
cd flaky-detector
docker compose up -d                 # optional: without it the backend uses SQLite

cd backend
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt pytest pytest-django
cp .env.example .env
python manage.py migrate
python manage.py seed_demo           # creates the public "demo-seed" project
python manage.py runserver

cd ../frontend && npm install && npm run dev          # http://localhost:5173
```

## Use it in your CI

Create a project in the app, copy its token, and upload the report after your tests:

```bash
pytest --junitxml=report.xml
pip install flaky-detector-cli
FLAKY_DETECTOR_URL=... FLAKY_DETECTOR_TOKEN=... flaky-detector submit report.xml
```

The CLI waits 30 seconds per request, so against a sleeping free-tier backend a `curl --retry` step is safer. [`flaky-demo`](https://github.com/Shreya-724/flaky-demo) has a working workflow.

## Limitations

- Scoring weights are heuristics, not fitted to labelled data.
- A test only reaches "flaky" with evidence from the same commit run more than once, such as a re-run.
- Free-tier cold starts: the API sleeps after 15 idle minutes.

## License

MIT, see [LICENSE](LICENSE).
