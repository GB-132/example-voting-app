# Example Voting App

# Vote App Pull-Request Docker Smoke Test

## What This Check Verifies
The GitHub Actions workflow (`.github/workflows/vote-smoke-test.yml`) runs on pull requests and verifies that the `vote` service Docker image builds and serves traffic:
1. Builds `./vote/Dockerfile` using `./vote` as the build context.
2. Starts a container from the newly built image with container port `80` mapped to host port `8080`.
3. Retries `GET http://127.0.0.1:8080/` within a bounded 60-second timeout until the container returns **HTTP 200**.
4. Prints container logs if startup or the HTTP check fails, then removes the test container before exiting.

## Baseline, Final Commit, and Tool Versions
- **Baseline commit:** `63e9150ca17af4ed05880d4245e486481f73fcb4`
- **Final tested commit:** `400115e82923bdb502283b41e840368ae6012897`
- **GitHub Actions runner:** `ubuntu-24.04`
- **Docker version (runner / local):** `400115e82923bdb502283b41e840368ae6012897`
- **Git version:** `400115e82923bdb502283b41e840368ae6012897`

## How to Rerun It
- **In GitHub Actions:** Push a new commit to the `assessment-ci` branch, reopen/synchronize the pull request, or click **Re-run all jobs** on the **Vote Docker Smoke Test** workflow run in the **Actions** tab.
- **Locally with Docker:**
  ```bash
  docker build -t vote-smoke-test -f ./vote/Dockerfile ./vote
  docker run -d --name vote-smoke-test -p 8080:80 vote-smoke-test
  curl -i [http://127.0.0.1:8080/](http://127.0.0.1:8080/)
  docker rm -f vote-smoke-test

## Limitation

This smoke test verifies only that the Vote application Docker image starts and serves its root page with HTTP 200. It does not test vote submission, Redis integration, or the complete application stack.

## Tool Versions

- Docker version: `REPLACE_WITH_ACTUAL_DOCKER_VERSION`
- Git version: `REPLACE_WITH_ACTUAL_GIT_VERSION`
- GitHub Actions runner: `ubuntu-24.04`

## Assessment Details

- Baseline commit: `63e9150ca17af4ed05880d4245e486481f73fcb4`
- Final tested commit: `400115e82923bdb502283b41e840368ae6012897`

## Tool Versions

- Docker version: `Docker version 29.7.2, build a7dcaa6`
- Git version: `git version 2.53.0.windows.1`
- GitHub Actions runner: `ubuntu-24.04`

## Assessment Details

- Baseline commit: `63e9150ca17af4ed05880d4245e486481f73fcb4`
- Final commit: `412b52b0abd17bb262d1812003c32151e40226a2`