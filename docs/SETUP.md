# Install Docker and verify your environment

Run these commands **on your MacBook, Linux computer or WSL terminal**, not inside a sample container. Use Docker Desktop for macOS/Windows or Docker Engine and the Compose plugin on Linux.

## macOS

Install Docker Desktop using its official installer or Homebrew, then launch Docker Desktop and allow the engine to start:

```bash
# Install Docker Desktop using Homebrew; launch it afterwards.
brew install --cask docker-desktop
```

## Windows

Install Docker Desktop and enable WSL 2 when prompted. Use a Bash-compatible WSL terminal for the Unix-style examples. Linux users should follow Docker's current official distribution-specific installation instructions if system package names differ.

## Ubuntu — distribution packages

The book provides the Ubuntu repository route. Verify that your Ubuntu release offers these packages; otherwise use the supported Docker Engine repository instructions for your distribution.

```bash
# Refresh the Ubuntu package index.
sudo apt update
# Install the distribution Docker Engine and Compose plugin packages.
sudo apt install -y docker.io docker-compose-v2
# Start the Docker service now and enable it on future boots.
sudo systemctl enable --now docker
```

## Fedora — distribution packages

The book uses Moby and the distro-provided Compose package:

```bash
# Install Fedora's Moby engine and Compose packages.
sudo dnf install -y moby-engine docker-compose
# Start the Docker service now and enable it on future boots.
sudo systemctl enable --now docker
```

Alternatively, use Docker's official repository and Docker CE packages. **Do not mix** distribution-maintained Docker/Moby and upstream Docker CE packages on the same host.

## Confirm the engine and Compose

```bash
# Print the installed Docker CLI version.
docker --version
# Check connectivity to the Docker engine and display its configuration.
docker info
# Print the installed Compose plugin version.
docker compose version
# Run Docker's test image; --rm removes the completed container automatically.
docker run --rm hello-world
```

Docker Desktop should show the engine running. On Linux, confirm the daemon is started. If you receive a Docker socket permission error, check the daemon and access permissions. On Linux, membership of the `docker` group gives root-equivalent access—limit it to trusted users.

## Other tools

- Git to clone the repository
- `curl` to verify HTTP responses (or use a browser)
- Node.js and npm **on your host** for Chapter 13's lock-file preparation (optional to regenerate the committed locks in Chapters 3 and 4)
- Python 3 for the optional static repository checks
- Docker Hub account and GitHub Actions only if you decide to publish an image in Chapter 12

## Safety before starting

Check which ports are already in use (the labs commonly use 3000, 5000, 8080). Run experiments on a trusted local computer. Avoid real passwords in `.env`, Dockerfiles or shell history. Clean up containers after each isolated lab, but keep named data volumes until you intend to delete their contents.
