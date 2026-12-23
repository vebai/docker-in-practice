# Chapter 5 — Environment Variables and Secrets

[All chapters](../../README.md#choose-a-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

## Lab objective

Run the same image with default and overridden configuration; distinguish runtime environment settings from a temporary build secret.

**Success criteria:** The same image produces the three different greetings without rebuilding; the optional secret is available only during the build step.

**Where to run:** Use your local macOS/Linux terminal or Bash-compatible WSL 2 terminal, with Docker running. Start at the repository root initially; continue in `env-demo/` until you explicitly change to `buildkit-secret/`. Do not open a container shell to run Docker CLI commands. If you opened a new terminal or completed another example, return to the repository root before running a new example's `cd` command.

## Before you begin

Complete the [setup checks](../../docs/SETUP.md) first. Use a trusted local lab environment and ensure named containers, volumes and host ports are not already in use by unrelated work.

Use a disposable local Docker environment. Never commit real `.env` files or plaintext secret material. Example values are demonstrations, not production credentials.

The [environment demo](../../examples/chapter-05-environment-and-secrets/env-demo/) contains the application, Dockerfile and `.env.example`. The [BuildKit demo](../../examples/chapter-05-environment-and-secrets/buildkit-secret/) is separate. Do not overwrite an existing `.env` or `secret.txt`; move your own file to a safe location first.

## Build and run with defaults
From the repository root:

```bash
# Change into examples/chapter-05-environment-and-secrets/env-demo; subsequent commands use this directory.
cd examples/chapter-05-environment-and-secrets/env-demo
# Build using the Dockerfile in this directory and tag the image book-env-demo; . is the build context.
docker build -t book-env-demo .
# Start book-env-default in the background (-d); map host port 3000 to container port 3000 on loopback only.
docker run -d --name book-env-default -p 127.0.0.1:3000:3000 book-env-demo
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:3000
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-env-default
```

Expected: `Hello from MyApp on port 3000`.

## Override and use an environment file
```bash
# Start the same image with explicit runtime PORT and APP_NAME overrides.
docker run -d --name book-env-override -p 127.0.0.1:8080:8080 -e PORT=8080 -e APP_NAME=ProductionApp book-env-demo
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:8080
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-env-override
# Create the disposable local environment file from the supplied demo settings.
cp .env.example .env
# Load PORT and APP_NAME from .env and publish port 5000 locally.
docker run -d --name book-env-file -p 127.0.0.1:5000:5000 --env-file .env book-env-demo
# Request the published local HTTP endpoint; -f fails on an HTTP error response.
curl -f http://localhost:5000
# Stop if running and remove only the named lab container(s); do not delete unrelated resources.
docker rm -f book-env-file
# Delete only the disposable environment file created for this lab.
rm -f .env
```

Expect `Hello from ProductionApp on port 8080` for the override and `Hello from EnvFileApp on port 5000` for the file. The image stays the same. The runtime port changes with `PORT`, which is why both sides of the mapping are adjusted. Inspect environment variables **only with disposable demonstration values**; real secrets may appear in inspection output.

## Optional BuildKit secret mount
The `buildkit-secret/Dockerfile` demonstrates a temporary secret mount without writing the secret to an image layer. Use only an invented local test value and delete the temporary secret file afterwards.

```bash
# Change into ../buildkit-secret; subsequent commands use this directory.
cd ../buildkit-secret
# Write an invented secret to a temporary local file; never use a real credential here.
printf 'not-a-real-secret\n' > secret.txt
# Mount the disposable secret at build time using ID mysecret; tag the result.
docker build --secret id=mysecret,src=./secret.txt -t book-buildkit-secret .
# Delete the temporary demonstration secret file from your host.
rm -f secret.txt
```

The build should show the successful secret-mount step (a cached or compact build may hide its output); its value is not echoed. `ARG` and `ENV` are not a secure substitute for build secrets. The mount alone does not prevent a build command from leaking a secret if it explicitly copies or prints one.

## Troubleshooting and cleanup

If HTTP fails, check `docker ps -a`, the named container's logs and its port mapping before changing configuration. If a secret mount fails, check that BuildKit is available and `secret.txt` exists in the build directory. Remove only the lab containers and temporary files created above; the images may remain cached.

## Verify that you are finished

- Confirm the success criteria at the top of this guide against your own observed output; IDs, timestamps, image sizes and timings can differ.
- If a step fails, collect the error and inspect the named lab resources before applying a fix. Repeat the original verification afterwards.
- Complete the cleanup above before starting the next exercise. Do not delete resources you did not create for this lab.

**Next:** [Chapter 6](../chapter-06-volumes-and-networks/README.md)

## Optional automated checkpoint

From the repository root (not the example directory), with Docker running and the [validation prerequisites](../../validation/README.md) satisfied:

```bash
# Ensure the validation scripts are executable on your local clone.
chmod +x validation/*.sh
# Run the automated checks for this chapter only; the harness uses separate lab resource names.
bash validation/run-all.sh --chapter 05
```

Review the [validation guide](../../validation/README.md) for checkpoint logs and cleanup. A PASS covers the automated checks, not every manual exercise.
