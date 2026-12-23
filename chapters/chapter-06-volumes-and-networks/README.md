# Chapter 6 — Volumes and Docker Networks

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Prove that named volumes persist across container replacement and that a user-defined network provides container-name resolution.

**Success criteria:** The second disposable container reads `hello`; the database readiness probe resolves `book-db` on the lab network, and the isolated probe fails.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root (`docker-in-practice/`); no example files are required. Commands after `docker run` execute inside disposable containers. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

Docker Engine must be running. These exercises use named resources `book-data` and `book-app-network` to avoid colliding with your own containers.

## Prove a named volume survives container replacement
```bash
# Create the Docker-managed named volume for persistent lab data.
docker volume create book-data
# Mount the named volume at /data and write hello from inside a disposable container.
docker run --rm -v book-data:/data alpine:3.24 sh -c 'echo hello > /data/message.txt'
# Mount the same volume in a new disposable container and read the saved file.
docker run --rm -v book-data:/data alpine:3.24 cat /data/message.txt
```

Expect `hello`. Both disposable containers have been removed; the value persists in the Docker-managed volume.

## Check service-name networking
```bash
# Create an isolated user-defined bridge network for this lab.
docker network create book-app-network
# Start PostgreSQL on the lab network with a disposable password; do not publish its port.
docker run -d --name book-db --network book-app-network -e POSTGRES_PASSWORD=example-password postgres:15-alpine
# Run a disposable readiness probe on the same network using book-db as the hostname.
docker run --rm --network book-app-network postgres:15-alpine pg_isready -h book-db -U postgres
# Inspect network settings and attached containers.
docker network inspect book-app-network
```

The first database readiness check may fail while PostgreSQL starts; repeat after a short delay. **Expect:** `book-db:5432 - accepting connections` once ready. This proves the network path and service-name resolution, not application credentials or database correctness.

## Deliberate network isolation
From your host terminal, run a new disposable probe without joining the named network:

```bash
# Run the probe off the lab network; name resolution/connectivity should fail.
docker run --rm postgres:15-alpine pg_isready -h book-db -U postgres
```

Expect a non-success response (often `no response`) because the default network cannot normally resolve `book-db`. A DNS-specific error is not guaranteed. Repeat the original named-network probe to verify recovery. Do not connect the database to all networks just to mask an incorrect configuration.

## Cleanup
```bash
# Stop and remove the disposable PostgreSQL container and its anonymous data volume.
# This deletes this lab database's temporary data, not the separate named book-data volume.
docker rm -f -v book-db
# Remove the lab network after its containers have been removed.
docker network rm book-app-network
```

The volume `book-data` is intentionally retained. Only when its contents are no longer needed:

```bash
# Permanently delete the named lab volume and its contents (only if no longer needed).
docker volume rm book-data
```

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 7](../chapter-07-health-checks/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 06
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
