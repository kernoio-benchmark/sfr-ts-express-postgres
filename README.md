# sfr-ts-express-postgres

Minimal TypeScript Express example with a `/health` endpoint.

## Build & Run

```bash
docker compose up --build
```

## Test

```bash
curl http://localhost:3005/health
# → {"status":"ok"}
```

## Stop

```bash
docker compose down
```
