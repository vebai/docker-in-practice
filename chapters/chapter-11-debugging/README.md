# Chapter 11 — Diagnose Broken Containers

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Reproduce a missing-dependency failure, inspect its exit code and logs, then rebuild with the smallest fix and verify recovery.

**Success criteria:** The broken image exits with code 127 and logs a missing `curl` command; the corrected image exits with code 0.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root initially, then `examples/chapter-11-debugging/`. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

This controlled failure uses Alpine and deliberately omits `curl`. It should be run **only in the example directory**.

Compare [app.sh](../../examples/chapter-11-debugging/app.sh), [broken.Dockerfile](../../examples/chapter-11-debugging/broken.Dockerfile) and [fixed.Dockerfile](../../examples/chapter-11-debugging/fixed.Dockerfile). The following foreground run is **expected** to fail; run the inspection commands afterwards even if that command exits non-zero.

## Build a broken image and gather evidence
From the repository root:

```bash
# Change into examples/chapter-11-debugging; subsequent commands use this directory.
cd examples/chapter-11-debugging
# Build using broken.Dockerfile and tag the image book-debug-broken; . is the build context.
docker build -f broken.Dockerfile -t book-debug-broken .
# Run the broken container in the foreground; its missing command should cause a non-zero exit.
docker run --name book-debug-broken book-debug-broken
# List running and stopped containers to inspect names, state and exit codes.
docker ps -a
# Read stdout/stderr retained for the named container.
docker logs book-debug-broken
# Read the recorded process exit code.
docker inspect --format='{{.State.ExitCode}}' book-debug-broken
```

Expected exit code: `127`, because the script calls `curl` but the image does not contain that command.

## Apply the smallest fix
```bash
# Build using fixed.Dockerfile and tag the image book-debug-fixed; . is the build context.
docker build -f fixed.Dockerfile -t book-debug-fixed .
# Run the rebuilt container in the foreground; curl should now print its version.
docker run --name book-debug-fixed book-debug-fixed
# Read the recorded process exit code.
docker inspect --format='{{.State.ExitCode}}' book-debug-fixed
```

Expected exit code: `0`. The fix adds the missing package rather than hiding or restarting the failing command.

## Cleanup
```bash
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-debug-broken book-debug-fixed
# Remove only the two named lab image tags if they are no longer needed.
docker image rm book-debug-broken book-debug-fixed
```

Check actual names before removing resources; do not run broad prune commands.

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 12](../chapter-12-container-cicd/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 11
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
