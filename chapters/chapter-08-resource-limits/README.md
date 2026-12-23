# Chapter 8 — CPU and Memory Limits

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Apply CPU and memory constraints and distinguish configured resource limits, observed usage and evidence of an OOM-related exit.

**Success criteria:** Inspection reports 268435456 bytes and 500000000 NanoCPUs; the running idle container normally uses less than the limits.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root (`docker-in-practice/`); no example files are required. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

This local exercise intentionally restricts CPU and memory. On shared machines, avoid stressing resources or creating a deliberate out-of-memory condition unless you have permission.

## Apply and observe limits
```bash
# Start an idle container in the background with 256 MiB memory and half a CPU.
docker run -d --name book-limits --memory=256m --cpus=0.5 alpine:3.24 sh -c 'while true; do sleep 5; done'
# Read the configured memory limit in bytes and CPU limit in billionths of a CPU.
docker inspect --format='Memory={{.HostConfig.Memory}} NanoCPUs={{.HostConfig.NanoCpus}}' book-limits
# Capture a single snapshot of observed resource usage rather than streaming.
docker stats --no-stream book-limits
```

Expect the `inspect` result to show the requested limits. `docker stats` shows observed usage, which may be low for this idle example. Inspect limits separately from observed CPU and memory use.

## Diagnose resource-related exits
```bash
# List running and stopped containers to inspect names, state and exit codes.
docker ps -a
# Check whether Docker recorded an out-of-memory kill.
docker inspect --format='{{.State.OOMKilled}}' book-limits
# Read the recorded process exit code.
docker inspect --format='{{.State.ExitCode}}' book-limits
```

The idle container normally reports `false` and exit code `0` while running; it is not an OOM reproduction. An OOM-killed container may report `OOMKilled=true` and exit code 137, but 137 alone does not prove an OOM event.

## Cleanup
```bash
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-limits
```

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 9](../chapter-09-container-logs/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 08
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
