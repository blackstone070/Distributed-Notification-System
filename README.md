# Distributed Notification System

**Status: early scaffold.** The goal is a service that queues email and webhook notifications and delivers them from background workers.

**Working now:** a FastAPI app with a health check, and a Docker Compose setup with PostgreSQL and Redis.

**Planned:** a jobs API, database models, and a worker with retries.

## Run it

```bash
cp .env.example .env    # then set a password
docker compose up --build
```

Health check: http://localhost:8000

For a finished system built on similar ideas, see [taskrelay](https://github.com/blackstone070/taskrelay).
