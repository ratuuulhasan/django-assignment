# Django Assignment

A Django coursework project organized into modules for accounts, document workflows, dashboards, analytics, notifications, and assistant features.

## Project layout

- [apps/](apps/) — application modules, including `documents`, `ai_engine`, and `assistant`.
- [config/](config/) — Django project configuration.
- [requirements/](requirements/) — base, development, and production dependencies.
- [docker-compose.yml](docker-compose.yml) — local services, including PostgreSQL and Redis.

## Local setup with Docker

Install Docker with Compose. From the repository root, copy `.env.example` to `.env` and review the values for your local environment.

```bash
docker compose up --build
```

See the Compose file for the web port and service configuration. Use local development values in `.env` and keep credentials out of version control.
