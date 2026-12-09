# Jadok

Intelligent search service for restaurants and cafes. Users describe what they want in natural language, and Jadok recommends matching places on a map and explains why each one fits.

## About

Information about menus, prices, location and opening hours is scattered, often incomplete or outdated, and maps and catalogs force users to compare options by hand. Jadok combines structured search, LLM-based query understanding, data collected from multiple sources, and personalized recommendations.

## Documentation

- [Set of documentation](docs/Jadoc_docs.pdf)

- [Feasibility study](docs/feasibility/feasibility_study.docx)
- [Technical specification](docs/requirements/technical_specification.docx)
- [UML diagrams and prototype](docs/uml/uml_diagrams.docx)
- [Data model, API, architecture](docs/architecture/architecture_and_api.docx)

## Build and Run

**Requirements:** Git, Docker with Docker Compose, an LLM API key.

1. Clone the repository:
   ```bash
   git clone https://github.com/romankevichalex/jadok
   cd jadok
   ```
2. Create the environment file and fill it in:
   ```bash
   cp config/.env.example .env
   ```
   Main variables: `LLM_API_KEY`, `LLM_PROVIDER`, `LLM_MODEL`, `POSTGRES_URL`, `REDIS_URL`, `ELASTICSEARCH_URL`.
3. Start all services (backend, frontend, PostgreSQL, Redis, Elasticsearch):
   ```bash
   docker compose -f config/docker-compose.yml up --build
   ```
4. Apply database migrations:
   ```bash
   docker compose -f config/docker-compose.yml exec backend uv run alembic upgrade head
   ```
5. Open the app at `http://localhost:<port>`. The API docs are served by FastAPI at `/docs`.

## For Developers

### Getting Started

1. Read the [technical specification](docs/requirements/technical_specification.docx) and the [architecture document](docs/architecture/architecture_and_api.docx).
2. Copy `config/.env.example` to `.env`. Never commit `.env`.
3. Install [uv](https://docs.astral.sh/uv/) and run the backend locally (without Docker):
   ```bash
   cd src/backend
   uv sync
   uv run uvicorn app.main:app --reload
   ```
4. Run the frontend locally:
   ```bash
   cd src/frontend
   npm install
   npm run dev
   ```
5. Run the tests:
   ```bash
   cd src/backend
   uv run pytest
   ```

To develop without spending LLM tokens, use the mock `LLMProvider` adapter (set `LLM_PROVIDER=mock`).
