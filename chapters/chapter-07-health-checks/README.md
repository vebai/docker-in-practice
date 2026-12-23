# Chapter 7 — Docker Health Checks

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Compare a healthy container with a running but unhealthy container, and diagnose the failed probe using inspection evidence.

**Success criteria:** The normal container becomes `healthy`; the broken probe becomes `unhealthy` while its application may still return HTTP 200.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root initially, then `examples/chapter-07-health-checks/`. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

This standalone Node.js application has a `/health` endpoint and a Dockerfile health check. `curl` is installed **inside** its Alpine-based image.

Files: [working Dockerfile](../../examples/chapter-07-health-checks/Dockerfile), [broken Dockerfile](../../examples/chapter-07-health-checks/broken.Dockerfile) and [app.js](../../examples/chapter-07-health-checks/app.js).

## Build and verify application health
From the repository root:

```bash
# Change into examples/chapter-07-health-checks; subsequent commands use this directory.
cd examples/chapter-07-health-checks
# Build using the Dockerfile in this directory and tag the image book-health; . is the build context.
docker build -t book-health .
# Start book-health in the background (-d); map host port 3000 to container port 3000 on loopback only.
docker run -d --name book-health -p 127.0.0.1:3000:3000 book-health
# Request the HTTP health endpoint; -f fails on an HTTP error response.
curl -f http://localhost:3000/health
# Read just the container's current health status.
docker inspect --format='{{.State.Health.Status}}' book-health
```

Expect `OK`; health may be `starting` briefly before becoming `healthy`.

## Controlled unhealthy example
```bash
# Build using broken.Dockerfile and tag the image book-health-broken; . is the build context.
docker build -f broken.Dockerfile -t book-health-broken .
# Start book-health-broken in the background (-d); map host port 3001 to container port 3000 on loopback only.
docker run -d --name book-health-broken -p 127.0.0.1:3001:3000 book-health-broken
# Read just the container's current health status.
docker inspect --format='{{.State.Health.Status}}' book-health-broken
# Inspect health-probe results, including recent exit codes and output.
docker inspect --format='{{json .State.Health}}' book-health-broken
```

Repeat the status and JSON inspection after several probe intervals. Check that the same application still answers `/health` on host port 3001:

```bash
# Request the HTTP health endpoint; -f fails on an HTTP error response.
curl -f http://localhost:3001/health
```

After the retry threshold, expect `unhealthy` because the health probe requests a deliberately missing path. **Running does not equal healthy.** Docker does not restart a running container solely because it becomes unhealthy.

## Cleanup
```bash
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-health book-health-broken
```

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 8](../chapter-08-resource-limits/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 07
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
