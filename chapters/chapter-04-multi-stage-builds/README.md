# Chapter 4 — Multi-stage Builds

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Compare a single-stage image with a multi-stage image and verify that the smaller runtime still serves the same application.

**Success criteria:** The multi-stage Go image is typically smaller, serves the same greeting and does not require Go on the host. The optional frontend serves `Multi-stage frontend example`.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root for each `cd` command; continue in the chosen example directory until that exercise is complete. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

Docker Engine must be running. The Go example includes a complete source file; the compiler runs **inside the builder image**, so Go is not required on the host.

## Build both Go images

Compare [single.Dockerfile](../../examples/chapter-04-multi-stage-builds/go-demo/single.Dockerfile) with [multi.Dockerfile](../../examples/chapter-04-multi-stage-builds/go-demo/multi.Dockerfile). Both compile the same [main.go](../../examples/chapter-04-multi-stage-builds/go-demo/main.go). 
From the repository root:

```bash
# Change into examples/chapter-04-multi-stage-builds/go-demo; subsequent commands use this directory.
cd examples/chapter-04-multi-stage-builds/go-demo
# Build using single.Dockerfile and tag the image book-go-single; . is the build context.
docker build -f single.Dockerfile -t book-go-single .
# Build using multi.Dockerfile and tag the image book-go-multi; . is the build context.
docker build -f multi.Dockerfile -t book-go-multi .
# Show the size and tag of this image for comparison.
docker image ls book-go-single
# Show the size and tag of this image for comparison.
docker image ls book-go-multi
# Show the final image's layers and their sizes.
docker history book-go-multi
```

The multi-stage image should be smaller because it does not include Go build tools. Check actual sizes instead of assuming a fixed number of MB.

## Verify the built application
```bash
# Start book-go-web in the background (-d); map host port 8080 to container port 8080 on loopback only.
docker run -d --name book-go-web -p 127.0.0.1:8080:8080 book-go-multi
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:8080
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-go-web
```

Expect **Hello from Docker!**.

## Optional Node.js frontend build
From the repository root:

```bash
# Change into examples/chapter-04-multi-stage-builds/node-frontend-demo; subsequent commands use this directory.
cd examples/chapter-04-multi-stage-builds/node-frontend-demo
# Build using the Dockerfile in this directory and tag the image book-frontend-multi; . is the build context.
docker build -t book-frontend-multi .
# Start book-frontend in the background (-d); map host port 8080 to container port 80 on loopback only.
docker run -d --name book-frontend -p 127.0.0.1:8080:80 book-frontend-multi
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:8080
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-frontend
```

The committed lock file is used by `npm ci` inside the build; regenerating it with host `npm install` is optional. Here `npm run build` produces a small `dist/` directory, which the final Nginx image serves. The Node build image does not appear in the final runtime image. Run one port-8080 lab at a time.

## If the build fails

Inspect `COPY --from=builder` paths. The source exercise deliberately misspells an artefact; the error should point at the missing path, not an AWS or network problem. Restore the correct source path `/app/myapp` in the multi-stage Dockerfile and rebuild. If the deliberate failure is performed, use a temporary copy and remove it afterwards.

## Cleanup

The containers have been removed in the steps above. Images can remain cached. Remove only the named images you built if you no longer need them; see [Cleanup](../../docs/CLEANUP.md).

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 5](../chapter-05-environment-and-secrets/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 04
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
