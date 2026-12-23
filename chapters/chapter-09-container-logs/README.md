# Chapter 9 — Container Logs and Log Drivers

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Generate logs, filter them by time and length, and inspect the logging driver without changing global daemon settings.

**Success criteria:** Timestamped log lines appear and filtering changes the selected window; the configured logging driver is visible.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root (`docker-in-practice/`); no example files are required. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

This is a local, disposable logging exercise. Avoid printing real credentials or personal information into container logs.

## Generate and inspect stdout logs
```bash
# Start an Alpine shell loop that writes a timestamped stdout message every two seconds.
docker run -d --name book-log-demo alpine:3.24 sh -c 'i=0; while true; do echo "$(date): Log line $i"; i=$((i+1)); sleep 2; done'
# Read stdout/stderr retained for the named container.
docker logs book-log-demo
# Show only the last five log lines.
docker logs --tail 5 book-log-demo
# Show log entries from the last ten seconds.
docker logs --since 10s book-log-demo
# Display Docker's timestamp alongside each log line.
docker logs --timestamps book-log-demo
# Show the logging driver configured for this container.
docker inspect --format='{{.HostConfig.LogConfig.Type}}' book-log-demo
```

To follow logs live, run the following in your local terminal, then press `Ctrl+C` to stop following (the container continues running):

```bash
# Follow stdout/stderr live; Ctrl+C stops following, not the container.
docker logs -f book-log-demo
```

Expect timestamped lines with increasing counters. Wait several seconds before filtering by `--since`; an empty recent window is not necessarily a fault.

## Why logs can be absent
`docker logs` reads the container's stdout/stderr streams as supported by its log driver. A process that writes only to a file inside a container may produce no useful `docker logs` output. Inspect the application logging destination before changing the log driver.

## Cleanup
```bash
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-log-demo
```

Do not overwrite a host-wide Docker daemon configuration just to perform this exercise. The book discusses log rotation; per-container settings are safer for learning.

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 10](../chapter-10-docker-compose/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 09
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
