# Chapter 12 — Build and Publish Images

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Build and smoke-test an image locally, then understand the separate optional registry publication workflow and its evidence.

**Success criteria:** The local image serves the greeting; only an explicitly enabled successful remote push establishes a published registry tag and digest.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root initially, then `examples/chapter-12-container-cicd/ci-flask/`. Remote workflows, if enabled, run in a CI runner, not on your workstation. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

This chapter separates **local image verification** from **publishing an image to a registry**. Publishing needs your own Docker Hub account and explicit registry credentials; it is optional.

Files: [Dockerfile](../../examples/chapter-12-container-cicd/ci-flask/Dockerfile), [Flask application](../../examples/chapter-12-container-cicd/ci-flask/app.py) and [requirements](../../examples/chapter-12-container-cicd/ci-flask/requirements.txt).

## Build and smoke-test the Flask image locally
From the repository root:

```bash
# Change into examples/chapter-12-container-cicd/ci-flask; subsequent commands use this directory.
cd examples/chapter-12-container-cicd/ci-flask
# Build using the Dockerfile in this directory and tag the image book-ci-flask:test; . is the build context.
docker build -t book-ci-flask:test .
# Start book-ci-flask in the background (-d); map host port 5000 to container port 5000 on loopback only.
docker run -d --name book-ci-flask -p 127.0.0.1:5000:5000 book-ci-flask:test
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:5000/
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-ci-flask
```

Expected: `Hello from Docker!`. Wait for Flask to start; if verification fails, inspect the running container's logs before removing it.

## Optional GitHub Actions publishing
The example `.github/workflows/build.example.yml` lives **inside this example directory** and therefore is not automatically active in the root repository. To run it, copy and adapt the workflow into `.github/workflows/build.yml` of **your own practice repository**, set up Docker Hub secrets `DOCKER_USERNAME` and `DOCKER_TOKEN`, and review permissions, registry, branch and action versions first.

Pull requests should build and test but should not push an image. Publishing can create public images, so enable it only with your explicit authorisation. The [GitHub Actions template](../../examples/chapter-12-container-cicd/ci-flask/.github/workflows/build.example.yml) checks out the code, builds it, runs an HTTP smoke test, logs in only for non-PR builds, and pushes tags based on the commit and main branch. The [GitLab CI template](../../examples/chapter-12-container-cicd/ci-flask/.gitlab-ci.example.yml) is also inactive by default and assumes a suitable Docker-enabled runner; it builds and pushes but does not implement the same smoke test. Run the local test first.

## Verify a published image
Check the workflow's build/test steps, then check your registry's image tag and digest. A successful build alone does not prove that the image was pushed or is deployable. Never commit a registry access token.

## Cleanup
Remove the named local lab container and any images you explicitly created. Registry images are managed separately and are **not** removed by local `docker image rm`.

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 13](../chapter-13-final-project/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 12
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
