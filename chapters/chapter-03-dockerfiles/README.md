# Chapter 3 — Writing Practical Dockerfiles

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Build three independent application images and verify each over HTTP. Observe how the Dockerfile and build context determine the result.

**Success criteria:** Each of the three builds returns `Hello from Docker!` (HTML for the static site). Run the examples in order and remove the previous container before reusing port 8080.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root for each `cd` command; the remaining commands run in the selected example directory. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

Docker must be running. The [Node example](../../examples/chapter-03-dockerfiles/node-demo/) includes a committed lock file, so Docker can build it without host Node.js/npm. Host npm is only needed if you intentionally regenerate the lock file. Run each build from the stated example directory.

## Static site: Dockerfile and Nginx

Files: [Dockerfile](../../examples/chapter-03-dockerfiles/static-site/Dockerfile) and [index.html](../../examples/chapter-03-dockerfiles/static-site/index.html). Start from the repository root.
```bash
# Change into examples/chapter-03-dockerfiles/static-site; subsequent commands use this directory.
cd examples/chapter-03-dockerfiles/static-site
# Build using the Dockerfile in this directory and tag the image book-static-site; . is the build context.
docker build -t book-static-site .
# Start book-static-site in the background (-d); map host port 8080 to container port 80 on loopback only.
docker run -d --name book-static-site -p 127.0.0.1:8080:80 book-static-site
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:8080
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-static-site
```

Expect **Hello from Docker!** in the HTML response.

## Node.js image and dependency caching
From the repository root:

```bash
# Change into examples/chapter-03-dockerfiles/node-demo; subsequent commands use this directory.
cd examples/chapter-03-dockerfiles/node-demo
# Build using the Dockerfile in this directory and tag the image book-node-demo; . is the build context.
docker build -t book-node-demo .
# Start book-node-demo in the background (-d); map host port 8080 to container port 3000 on loopback only.
docker run -d --name book-node-demo -p 127.0.0.1:8080:3000 book-node-demo
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:8080
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-node-demo
```

The supplied `package-lock.json` enables `npm ci` inside the build. If you intentionally regenerate it, run `npm install` in this example directory. After removing the test container, stay in the Node example directory and rebuild without editing:

```bash
# Build using the Dockerfile in this directory and tag the image book-node-demo; . is the build context.
docker build -t book-node-demo .
```

Expect cached build steps where the inputs have not changed. Keep `node_modules/` out of the image context.

## Python image

Files: [Dockerfile](../../examples/chapter-03-dockerfiles/python-demo/Dockerfile), [app.py](../../examples/chapter-03-dockerfiles/python-demo/app.py) and [requirements.txt](../../examples/chapter-03-dockerfiles/python-demo/requirements.txt).

From the repository root:

```bash
# Change into examples/chapter-03-dockerfiles/python-demo; subsequent commands use this directory.
cd examples/chapter-03-dockerfiles/python-demo
# Build using the Dockerfile in this directory and tag the image book-python-demo; . is the build context.
docker build -t book-python-demo .
# Start book-python-demo in the background (-d); map host port 8080 to container port 8000 on loopback only.
docker run -d --name book-python-demo -p 127.0.0.1:8080:8000 book-python-demo
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:8080
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-python-demo
```

The example uses Flask's development server for local learning, not production. Verify the actual Docker image and exit state with `docker ps -a` and `docker logs` if either example fails.

## If HTTP verification fails or a host port is occupied

Inspect the lab container first with `docker ps -a`, `docker logs` and
`docker port`. On macOS, `lsof -nP -iTCP:8080 -sTCP:LISTEN` identifies a
process already listening on port 8080. Choose a free *host* port such as
18080 rather than stopping unrelated processes; leave the image's internal
port unchanged. For HTTP startup races, wait for the application startup
message and retry with `curl --noproxy '*'` before changing the Dockerfile.

These steps were observed during the November 2026 Intel Mac live validation.

## Cleanup
Use only the named lab containers above. Images may remain cached; remove them individually if no longer required. Running these three examples sequentially avoids port 8080 conflicts.

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 4](../chapter-04-multi-stage-builds/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 03
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
