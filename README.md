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


## DevOps Assessment: Vote Docker Image Smoke Test
### Objective

The objective of this assessment is to implement a reliable GitHub Actions pull-request check for the Vote application.

The workflow verifies that the Docker image:

    Builds successfully.
    Starts inside a Docker container.
    Serves the root webpage.
    Returns HTTP 200 within a bounded timeout.

A successful Docker build alone does not count as a pass.

### GitHub Actions Workflow

Workflow File: .github/workflows/vote-smoke.yml

The workflow runs automatically when a pull request is opened, reopened, or updated.

### Workflow Steps: 

    Checks out the pull request code.
    Builds the existing ./vote/Dockerfile using ./vote as context.
    Starts a container from the newly built image.
    Maps container port 80 to host port 18080.
    Sends an HTTP GET request to /.
    Retries up to 30 times while the application starts.
    Passes only when the application returns HTTP 200.
    Displays container logs if the test fails.
    Removes the test container after execution.

The workflow uses a GitHub-hosted Ubuntu 24.04 runner

### Smoke Test Results

Status: PASSED

GitHub Actions run: [https://github.com/Manahil-c/example-voting-app/actions/runs/48090507437](context:other?url=https%3A%2F%2Fgithub.com%2FManahil-c%2Fexample-voting-app%2Factions%2Fruns%2F48090507437)

Observed output:

Attempt 1/30: HTTP 000
PASS: Vote application returned HTTP 200

### Result Explanation

The first HTTP request did not establish a successful connection.

This occurred while the application was starting.

The workflow retried the request and successfully received HTTP 200.

This demonstrates why the smoke test includes retries instead of assuming that the application is ready immediately.

The GitHub Actions job completed successfully.

### How to Rerun:

    Open the repository's Actions tab.
    Select "Vote Image Smoke Test".
    Open the relevant workflow run.
    Select "Re-run jobs" if available.

Alternatively, push another commit to the open pull request to trigger the workflow again.

### Troubleshooting

If the smoke test fails:

    Check whether the Docker image built successfully.
    Check whether the container started.
    Review the container logs.
    Check whether the application is listening on port 80.
    Check the HTTP response status.

The workflow automatically prints container logs on failure before removing the test container.

### Limitations:

This smoke test only verifies that the Vote application starts and serves its root webpage.

It does not verify vote submission, Redis connectivity, database operations, or the complete application stack.

### Security and CI Constraints

The workflow:

    Uses the pull_request trigger.
    Uses a standard GitHub-hosted Ubuntu 24.04 runner.
    Requires only read access to repository contents.
    Does not require deployment credentials.
    Does not use application secrets.
    Does not publish Docker images.
    Does not deploy infrastructure.
    Removes the test container after execution.

### Assessment Information
Repository

[https://github.com/Manahil-c/example-voting-app](context:other?url=https%3A%2F%2Fgithub.com%2FManahil-c%2Fexample-voting-app)
Pull Request

[https://github.com/Manahil-c/example-voting-app/pull/1](context:other?url=https%3A%2F%2Fgithub.com%2FManahil-c%2Fexample-voting-app%2Fpull%2F1)
Assessment Baseline

63e9150ca17af4ed05880d4245e486481f73fcb4
Initial Workflow Commit

edcbd980686a739b1c8b3a98aa575399644f5a0d
Successful CI Checkout Commit

b501b58c70928e6e08ec132976dfeef3cf006fd2

This is the pull-request merge commit checked out during the successful GitHub Actions run.
Tested PR Branch Commit

edcbd980686a739b1c8b3a98aa575399644f5a0d

### Tool Versions
Tool	Version
GitHub Runner	ubuntu-24.04
Docker Client	28.0.4
Docker Server	28.0.4
Docker API	1.48
curl	8.5.0
Git	2.56.1
GitHub Checkout Action	actions/checkout@v4

### Verification

The initial pull-request smoke test completed successfully.

The Docker image built, the container started, and the application returned HTTP 200.
The test container was removed after execution.




