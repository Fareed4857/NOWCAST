# Deploy

This folder contains Docker resources to run the full Weather Dashboard stack locally.

## Files
- `docker-compose.yml`: Defines services (postgres, redis, backend, pgadmin, frontend).
- `.env` (create from template): Secrets and configuration used by compose.
- `env.template`: Example values to copy into `.env`.

## Quick start
1. Copy the template and edit secrets/keys:
   ```bash
   cp env.template .env
   ```
2. Start the stack:
   ```bash
   docker compose --env-file .env -f docker-compose.yml up -d
   ```
3. Open the app:
   - Frontend: `http://localhost:3232`
   - API (proxied): `http://localhost:3232/api`
   - pgAdmin: `http://localhost:5050` (optional)

## Stop & cleanup
```bash
# Stop containers (keep data)
docker compose down

# Remove containers + volumes (DANGER: deletes DB)
docker compose down -v
```

## Notes
- Backend and database are on a private bridge network and the frontend proxies `/api` to backend.
- Adjust variables in `.env` to match your environment (DB credentials, JWT, SMTP, API keys).
