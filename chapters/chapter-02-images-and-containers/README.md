# Chapter 2 — Images, Containers and Registries

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Pull an image, publish a container port, inspect its configuration and logs, and recognise an invalid image tag.

**Success criteria:** The Nginx response succeeds, the published port and container state are visible, and the invalid tag fails independently of Docker Engine health.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root (`docker-in-practice/`); no example files are required. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

Docker Engine must be running. This is independent of the other example directories.

## Run an image and inspect its container
```bash
# Download nginx:alpine into the local image cache.
docker pull nginx:alpine
# Start docker-book-nginx in the background (-d); map host port 8080 to container port 80 on loopback only.
docker run -d --name docker-book-nginx -p 127.0.0.1:8080:80 nginx:alpine
# List running containers and their published ports.
docker ps
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:8080
# Show the container configuration, runtime state, network and mount details.
docker inspect docker-book-nginx
# Read stdout/stderr retained for the named container.
docker logs docker-book-nginx
```

**Expect:** an Nginx HTML response. `docker ps` shows the published local port. `docker inspect` exposes the container's actual configuration and state.

The mapping `127.0.0.1:8080:80` exposes container port 80 on host port 8080, reachable only locally. If 8080 is already in use, choose a free host port and update the URL; do not stop unrelated containers. If the first request fails immediately after startup, check logs and retry.

## Deliberate failure
```bash
# Deliberately request an invalid image reference; a pull error is expected.
docker run --rm nginx:this-tag-should-not-exist-12345
```

Expect an image manifest or pull error. Compare its image reference with the successful image. Inspect the error message before trying another tag.

## Cleanup
```bash
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f docker-book-nginx
```

Only remove this explicitly named lab container. The image can remain cached.

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 3](../chapter-03-dockerfiles/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 02
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
