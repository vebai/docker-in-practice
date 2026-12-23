# Chapter 1 — Why Docker Exists

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Run a disposable container, observe its output, and distinguish a working Docker engine from an image-pull failure.

**Success criteria:** `Hello from Docker!` is printed; the deliberate invalid reference fails and no test container is left running.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root (`docker-in-practice/`); no example files are required. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

Install and verify Docker using the [setup guide](../../docs/SETUP.md).

## Run, observe and inspect
```bash
# Run Docker's test image; --rm removes the completed container automatically.
docker run --rm hello-world
# List running and stopped containers to inspect names, state and exit codes.
docker ps -a
# List locally cached images and their tags and sizes.
docker image ls
```

**Expect:** `Hello from Docker!` and a local `hello-world` image. `--rm` removes the completed test container, so `docker ps -a` may not list it.

## Break and diagnose
```bash
# Deliberately request an invalid image reference; a pull error is expected.
docker run --rm image-that-does-not-exist
```

Expect a pull error. Read the exact image reference and registry error before changing anything. Do not interpret a registry failure as proof that Docker Engine is broken.

## Diagnose common startup problems

If the first command fails, distinguish `Cannot connect to the Docker daemon` (engine/access problem) from a pull or DNS error (image/registry/network problem). Start Docker Desktop or check your engine using [Setup](../../docs/SETUP.md) before retrying. The second failure is deliberate; do not treat it as a failing lab.

## Cleanup
The disposable container has already been removed by `--rm`. The downloaded `hello-world` image may remain cached and is safe to keep for later labs.

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 2](../chapter-02-images-and-containers/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 01
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
