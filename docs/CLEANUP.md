# Clean up Docker learning resources

Run commands in your local terminal, not inside a container. Each chapter README lists its own container names. Inspect what exists before removing anything:

```bash
# List running and stopped containers to inspect names, state and exit codes.
docker ps -a
# List locally cached images and their tags and sizes.
docker image ls
# List existing Docker volumes before cleanup.
docker volume ls
# List existing Docker networks before cleanup.
docker network ls
```

For Compose exercises, from their own example directory:

```bash
# Stop and remove this Compose project's containers/network; retain named volumes.
docker compose down
```

This removes the Compose containers and network but retains named volumes. If and only if you intend to **permanently delete the lab database contents**:

```bash
# Stop and remove the Compose resources AND permanently delete their named data volumes.
docker compose down -v
```

Use individual `docker rm`, `docker image rm`, `docker network rm` and `docker volume rm` commands for named lab resources after verifying they are no longer needed. Never use `docker system prune --volumes` as a routine cleanup step on a shared machine.
