# Example Voting App

# Vote App Pull-Request Docker Smoke Test

## What This Check Verifies

The GitHub Actions workflow (`.github/workflows/vote-smoke-test.yml`) runs on pull requests and verifies that the `vote` service Docker image builds and serves traffic:

1. Builds `./vote/Dockerfile` using `./vote` as the build context.
2. Starts a container from the newly built image with container port `80` mapped to host port `8080`.
3. Retries `GET http://127.0.0.1:8080/` within a bounded 60-second timeout until the container returns **HTTP 200**.
4. Prints container logs if the HTTP check fails, then removes the test container before exiting.

## Baseline and Workflow Details

- **Baseline commit:** `63e9150ca17af4ed05880d4245e486481f73fcb4`
- **Workflow implementation commit:** `8ed03ed875393a9450fb6451ef26ada3966c3d92*
- **GitHub Actions runner:** `ubuntu-24.04`

## How to Rerun It

- **In GitHub Actions:** Push a new commit to the `assessment-ci` branch, synchronize the pull request, or click **Re-run all jobs** on the **Vote Docker Smoke Test** workflow run in the **Actions** tab.
- **Locally with Docker:**

```bash
docker build -t vote-smoke-test -f ./vote/Dockerfile ./vote
docker run -d --name vote-smoke-test -p 8080:80 vote-smoke-test
curl -i http://127.0.0.1:8080/
docker rm -f vote-smoke-test
```

## Tool Versions

- **Local Docker:** `29.7.2`
- **Local Git:** `2.53.0.windows.1`
- **GitHub Actions runner:** `ubuntu-24.04`

## Limitation

This smoke test verifies only that the Vote application container starts and serves its root page with HTTP 200. It does not test vote submission, Redis integration, or the complete application stack.