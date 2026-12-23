# Chapter 13 — Final Project

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Build a Node.js API with PostgreSQL and Redis, verify HTTP and data paths, then prove data persists across Compose teardown and recreation.

**Success criteria:** The health endpoint returns `{"status":"ok"}`, a todo can be created and retrieved, and the same todo remains after a normal Compose down/up.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root initially, then `examples/chapter-13-final-project/` for every Compose command. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## What you will run
A Node.js todo API, PostgreSQL for persistent data and Redis for a short-lived todo-list cache. Compose manages their networking, database volume, health checks and startup dependencies.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

Docker and Docker Compose must be running. You need Node.js and npm installed **on your host** to generate the initial dependency lock file. Use only the supplied demonstration credentials in a trusted local learning environment. Check that `.env` does not already exist before copying the example. Review [compose.yaml](../../examples/chapter-13-final-project/compose.yaml), [Dockerfile](../../examples/chapter-13-final-project/Dockerfile) and [app.js](../../examples/chapter-13-final-project/app.js).

## Build and start
From the repository root:

```bash
# Change into examples/chapter-13-final-project; subsequent commands use this directory.
cd examples/chapter-13-final-project
# Install dependencies and generate package-lock.json for the Dockerfile's npm ci step.
npm install
# Create the disposable local environment file from the supplied demo settings.
cp .env.example .env
# Validate the Compose configuration without launching containers; silence normal output.
docker compose config --quiet
# Build the application image(s) defined by the current Compose configuration.
docker compose build
# Start or recreate the services in the background using the Compose configuration.
docker compose up -d
# List this project's running services, state, health and published ports.
docker compose ps
```

`npm install` creates `package-lock.json` for the Dockerfile's `npm ci` step. The HTTP port binds to `127.0.0.1` for local testing. The `.env` is ignored by Git and must never contain real production credentials. On first startup, wait for PostgreSQL and Redis health checks before testing the API.

## Verify application behaviour
```bash
# Request the HTTP health endpoint; -f fails on an HTTP error response.
curl -f http://localhost:3000/health
# Send a JSON POST request to create one todo; -f treats HTTP errors as failures.
curl -f -X POST http://localhost:3000/todos \
  -H 'Content-Type: application/json' \
  -d '{"task":"Learn Docker"}'
# Fetch the todo list; verify that the created task is present.
curl -f http://localhost:3000/todos
# Read recent Compose logs for the app service; inspect startup and errors.
docker compose logs --tail=50 app
```

Expected: `/health` returns `{"status":"ok"}`, the POST returns the created todo with an ID (HTTP 201), and GET returns a list including it. Each new POST creates another row, so repeating it may create duplicates. **The process health endpoint checks HTTP responsiveness; the POST/GET checks additionally prove actual database and cache paths.**

## Inspect the database and cache (optional)

Run these commands in the same local example directory after fetching the todo list. The actual SQL and Redis commands execute inside their respective service containers:

```bash
# Query the persisted records directly using the supplied demonstration database settings.
docker compose exec db psql -U user -d app -c 'SELECT id, task FROM todos ORDER BY id DESC;'
# Read the cached list from Redis; the entry expires after 30 seconds.
docker compose exec redis redis-cli GET todos
```

The SQL result should include the created task. If the cache entry has expired, fetch `/todos` again and repeat the Redis command promptly. An empty cache is not proof that the database lost data.

## Verify persistence without deleting data
```bash
# Stop and remove this Compose project's containers/network; retain named volumes.
docker compose down
# Start or recreate the services in the background using the Compose configuration.
docker compose up -d
# Fetch the todo list; verify that the created task is present.
curl -f http://localhost:3000/todos
```

The todo should still exist because PostgreSQL data is stored in the named volume. A restart can require waiting for health checks.

## Troubleshooting

Run these commands from the final project directory on your host:

```bash
# List all project containers, including stopped or failed services.
docker compose ps -a
# Read recent Compose logs for the db service; inspect startup and errors.
docker compose logs --tail=50 db
# Read recent Compose logs for the redis service; inspect startup and errors.
docker compose logs --tail=50 redis
# Read recent Compose logs for the app service; inspect startup and errors.
docker compose logs --tail=50 app
```

Look for a healthy database and cache, and `Listening on 3000` in the API log. Check that the database URL uses hostname `db`, not `localhost`, from inside the app. If `npm ci` reports a missing lock file, run `npm install` in this example directory before rebuilding.

## Cleanup
```bash
# Stop and remove this Compose project's containers/network; retain named volumes.
docker compose down
```

This retains todo data in the PostgreSQL volume. **Only if you deliberately want to erase all local todo data** (irreversible unless backed up), run:

```bash
# Stop and remove the Compose resources AND permanently delete their named data volumes.
docker compose down -v
```

When finished, remove the disposable `.env` created in this lab (not your own configuration):

```bash
# Delete only the disposable environment file created for this lab.
rm -f .env
```

Keep it if you plan to restart the retained database using the same demo settings. Never commit real credentials.

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Return to the chapter index](../../README.md#choose-a-chapter)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 13
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
