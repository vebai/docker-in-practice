# Chapter 10 — Docker Compose

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Start three services with Compose, verify HTTP and database connectivity, diagnose a host port conflict and retain database data.

**Success criteria:** Nginx serves its page, PostgreSQL answers the SQL query, and Compose reports the services. Database data remains after normal teardown.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root initially, then `examples/chapter-10-docker-compose/` for **all** Compose commands. `docker compose exec` runs the stated command inside the service container. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

Use modern `docker compose` syntax. This example runs **Nginx, a demonstration Node process and PostgreSQL** on a local Docker network. The web port binds to `127.0.0.1` so it is local-only. The password is deliberately fake; do not expose this stack or use its credential outside a disposable lab.

Inspect [compose.yaml](../../examples/chapter-10-docker-compose/compose.yaml) before starting. Its `app` service waits for database health. Use the same directory and Compose project throughout this exercise.

## Start and verify the stack
From the repository root:

```bash
# Change into examples/chapter-10-docker-compose; subsequent commands use this directory.
cd examples/chapter-10-docker-compose
# Validate the Compose configuration without launching containers; silence normal output.
docker compose config --quiet
# Start or recreate the services in the background using the Compose configuration.
docker compose up -d
# List this project's running services, state, health and published ports.
docker compose ps
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:8080
# Read recent Compose logs for the services; inspect startup and errors.
docker compose logs --tail=25
# Run a SQL query via psql inside the running db service; print its PostgreSQL version.
docker compose exec db psql -U postgres -d postgres -c 'SELECT version();'
```

Wait for `db` to become healthy and retry the HTTP and SQL checks if necessary. Expect the default Nginx page and a PostgreSQL version response. The Node `app` service is a demonstration process, not a web API; the Nginx page does not proxy to it.

## Deliberate port conflict
From the same local example directory, first stop the stack (retaining data). Create a named disposable blocker on port 18080 (first confirm that port is not already in use):

```bash
# Stop and remove this Compose project's containers/network; retain named volumes.
docker compose down
# Start book-compose-port-blocker in the background (-d); map host port 18080 to container port 80 on loopback only.
docker run -d --name book-compose-port-blocker -p 127.0.0.1:18080:80 nginx:alpine
```

Make a temporary copy of `compose.yaml` (only if `compose.port-test.yaml` does not already exist):

```bash
# Copy the Compose file so the deliberate port conflict does not modify the original.
cp compose.yaml compose.port-test.yaml
```

In your editor, change only the temporary file's `web` mapping from `127.0.0.1:8080:80` to `127.0.0.1:18080:80`, save it, then run:

```bash
# Attempt to start the modified test configuration; the occupied port should trigger an error.
docker compose -f compose.port-test.yaml up -d
```

Expect an error indicating the port is already allocated. Inspect the partial stack; then remove only the test stack containers and blocker, delete the temporary file and start the original again:

```bash
# List all project containers, including stopped or failed services.
docker compose -f compose.port-test.yaml ps -a
# Stop and remove this Compose project's containers/network; retain named volumes.
docker compose -f compose.port-test.yaml down
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-compose-port-blocker
# Delete only the temporary port-test configuration.
rm -f compose.port-test.yaml
# Start or recreate the services in the background using the Compose configuration.
docker compose up -d
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:8080
```

Retry the HTTP request after startup if necessary. The original mapping is unchanged.

## Cleanup and retained data
```bash
# Stop and remove this Compose project's containers/network; retain named volumes.
docker compose down
```

Named `db-data` volume persists. **Only to discard local database data**:

```bash
# Stop and remove the Compose resources AND permanently delete their named data volumes.
docker compose down -v
```

The `-v` option deletes the PostgreSQL data volume. Use it only when that data is no longer needed.

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 11](../chapter-11-debugging/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 10
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
