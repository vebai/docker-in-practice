# Troubleshooting Docker exercises

Run commands in your local terminal, not inside a container. Replace the example name `book-health` with the actual lab container name before executing. Use evidence before changing a configuration:

```bash
# List running and stopped containers to inspect names, state and exit codes.
docker ps -a
# Show the container configuration, runtime state, network and mount details.
docker inspect book-health
# Read stdout/stderr retained for the named container.
docker logs book-health
# List locally cached images and their tags and sizes.
docker image ls
# List existing Docker networks before cleanup.
docker network ls
# List existing Docker volumes before cleanup.
docker volume ls
```

Check the exact image tag, container state, exit code, logs, published ports, mount paths, network membership and health status. A container may be **running** but **unhealthy**; an exited container may still have logs. `docker exec` requires a running container.

For a Compose exercise, run these commands from the folder containing `compose.yaml`:

```bash
# List all project containers, including stopped or failed services.
docker compose ps -a
# Read recent Compose logs for the services; inspect startup and errors.
docker compose logs --tail=50
# Validate the Compose configuration without launching containers; silence normal output.
docker compose config --quiet
```

If a Node Dockerfile uses `npm ci`, check that `package-lock.json` exists. Chapters 3 and 4 include committed locks. Chapter 13 requires generating its lock with host `npm install` inside that *example directory* before building. If a port is already allocated, inspect the current listener instead of deleting unrelated containers. If a volume appears empty, check whether the correct volume is mounted and whether the data was written to that path.

Never paste real secrets into shared diagnostic logs. Prefer the smallest justified fix; then re-run the same verification that failed.
