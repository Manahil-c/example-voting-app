<img width="1220" height="2268" alt="image" src="https://github.com/user-attachments/assets/9f8fd81b-819f-4b4c-a74b-ddc9c232d778" /># Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.

====================================================

# DevOps Assessment: Vote Docker Image Smoke Test

## 1. Assessment Objective

The objective of this assessment was to implement a reliable GitHub Actions pull-request check for the Vote application.

The workflow verifies that the Docker image:

- Builds successfully.
- Starts inside a Docker container.
- Serves the root webpage.
- Returns HTTP 200 within a bounded timeout.

A successful Docker build alone does not count as a successful test. The application must also start correctly and respond successfully to an HTTP request.

## 2. GitHub Actions Workflow

**Workflow File:** `.github/workflows/vote-smoke.yml`

The workflow runs automatically whenever a pull request is:

- Opened.
- Reopened.
- Updated with new commits.

It uses a GitHub-hosted Ubuntu 24.04 runner to execute the Docker build and application smoke test.

## 3. Workflow Execution Steps

The GitHub Actions workflow performs the following steps:

1. **Checkout the Repository:** Uses `actions/checkout@v4` to check out the pull request code.
2. **Build the Docker Image:** Builds the existing `./vote/Dockerfile` using `./vote` as the build context.
3. **Start the Container:** Runs a container using the newly built Docker image.
4. **Configure Port Mapping:** Maps container port `80` to host port `18080`.
5. **Perform HTTP Smoke Test:** Sends an HTTP GET request to `http://localhost:18080/`.
6. **Retry Until Ready:** Retries the HTTP request up to 30 times while the application starts.
7. **Validate HTTP Response:** Passes only when the application returns HTTP status code `200`.
8. **Display Logs on Failure:** Prints Docker container logs if the smoke test fails.
9. **Clean Up:** Removes the test container after execution.

## 4. Smoke Test Results

**Status: PASSED**

**GitHub Actions Run:**  
[View Successful GitHub Actions Run](https://github.com/Manahil-c/example-voting-app/actions/runs/48090507437)

### Observed Output

```text
Attempt 1/30: HTTP 000
PASS: Vote application returned HTTP 200
```

The workflow successfully verified that the Vote application could start inside a Docker container and serve its root webpage.

The final HTTP response was `200`, confirming that the application was accessible through the configured host port.

## 5. Explanation of HTTP 000 and Retry Mechanism

During the initial smoke test, the first HTTP request returned:

```text
Attempt 1/30: HTTP 000
```

HTTP 000 is not an actual HTTP response status code. It indicates that the request did not establish a successful HTTP connection.

This happened while the application was still starting inside the Docker container.

Instead of immediately failing the workflow, the smoke test retried the request.

After the application became ready, the workflow successfully received:

```text
PASS: Vote application returned HTTP 200
```

This demonstrates why retry logic is important in container-based CI testing. Applications may require additional startup time before they become available to accept HTTP requests.

## 6. How to Rerun the Workflow

The workflow can be executed again through GitHub Actions:

1. Open the [example-voting-app repository](https://github.com/Manahil-c/example-voting-app).
2. Navigate to the **Actions** tab.
3. Select **Vote Image Smoke Test**.
4. Open the relevant workflow run.
5. Select **Re-run jobs**, if available.

Alternatively, push another commit to the open pull request to trigger the workflow again.

## 7. Troubleshooting

If the smoke test fails, the following checks can help identify the issue:

- **Docker Image Build:** Verify that the image builds successfully using the existing Dockerfile and build context.
- **Container Startup:** Confirm that the Docker container starts successfully.
- **Container Logs:** Review the logs to identify application startup errors or runtime issues.
- **Application Port:** Confirm that the application is listening on port `80` inside the container.
- **HTTP Response:** Verify that `http://localhost:18080/` returns HTTP 200.
- **Application Readiness:** Check whether the application requires additional startup time.

The workflow automatically prints container logs when the smoke test fails.

## 8. Limitations

This smoke test verifies only the basic runtime availability of the Vote application.

It confirms that:

- The Docker image builds successfully.
- The container starts.
- The application serves its root webpage.
- The root endpoint returns HTTP 200.

However, this test does not verify the complete functionality of the voting application.

The following areas are outside the scope of this assessment:

- Vote submission functionality.
- Redis connectivity.
- Database operations.
- Complete application-stack integration.
- End-to-end voting workflows.
- Application performance and load testing.

Additional integration and end-to-end tests would be required to validate these functionalities.

## 9. Security and CI Constraints

The workflow follows the assessment's CI and security requirements:

- Uses the `pull_request` trigger.
- Runs on a standard GitHub-hosted Ubuntu 24.04 runner.
- Requires only read access to repository contents.
- Does not require deployment credentials.
- Does not use application secrets.
- Does not publish Docker images.
- Does not deploy infrastructure.
- Removes the test container after execution.

## 10. Assessment Information

| Item | Details |
|---|---|
| Repository | [example-voting-app](https://github.com/Manahil-c/example-voting-app) |
| Pull Request | [Pull Request #1](https://github.com/Manahil-c/example-voting-app/pull/1) |
| Workflow | `.github/workflows/vote-smoke.yml` |
| Assessment Baseline | `63e9150ca17af4ed05880d4245e486481f73fcb4` |
| Initial Workflow Commit | `edcbd980686a739b1c8b3a98aa575399644f5a0d` |
| Successful CI Checkout Commit | `b501b58c70928e6e08ec132976dfeef3cf006fd2` |
| Tested PR Branch Commit | `edcbd980686a739b1c8b3a98aa575399644f5a0d` |

The successful GitHub Actions run checked out the pull-request merge commit identified above.

## 11. Tool Versions

| Tool | Version |
|---|---|
| GitHub Runner | `ubuntu-24.04` |
| Docker Client | `28.0.4` |
| Docker Server | `28.0.4` |
| Docker API | `1.48` |
| curl | `8.5.0` |
| Git | `2.56.1` |
| GitHub Checkout Action | `actions/checkout@v4` |

## 12. Verification and Conclusion

The initial pull-request smoke test completed successfully.

The Docker image was built, the container was started, and the application successfully served its root webpage.

Although the initial HTTP request returned `HTTP 000` during application startup, the retry mechanism allowed the application to become ready and successfully return HTTP 200.

**Final Assessment Result: PASSED**

This implementation demonstrates practical experience with Docker, GitHub Actions, CI automation, container lifecycle management, HTTP health verification, retry logic, and automated troubleshooting.


The Docker image built, the container started, and the application returned HTTP 200.
The test container was removed after execution.




