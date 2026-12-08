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


**DevOps Assessment: Vote Docker Image Smoke Test**
**Objective**

This GitHub Actions workflow verifies that the Vote application Docker image builds successfully, starts in a container, and serves its root webpage with HTTP 200.

**Workflow**

File: .github/workflows/vote-smoke.yml

The workflow runs automatically when a pull request is opened, reopened, or updated.

It performs the following steps:

    Checks out the pull request code.
    Builds the existing ./vote/Dockerfile using ./vote as context.
    Starts a container from the newly built image.
    Maps container port 80 to host port 18080.
    Sends an HTTP GET request to /.
    Retries up to 30 times while the application starts.
    Passes only when the application returns HTTP 200.
    Displays container logs if the test fails.
    Removes the test container after execution.

**Test Results**

Status: PASSED

GitHub Actions run: https://github.com/Manahil-c/example-voting-app/actions/runs/48090507437

Observed output:

Attempt 1/30: HTTP 000
PASS: Vote application returned HTTP 200

The first request could not connect because the application was not ready. The retry mechanism allowed the application to start before successfully receiving HTTP 200.

**How to Rerun**

    Open the repository's Actions tab.
    Select "Vote Image Smoke Test".
    Open the relevant workflow run.
    Select "Re-run jobs" if available.

Alternatively, push another commit to the open pull request to trigger the workflow again.

**Limitations**

This smoke test only verifies that the Vote application starts and serves its root webpage.

It does not verify vote submission, Redis connectivity, database operations, or the complete application stack.

**Assessment Information**

Baseline commit: 63e9150ca17af4ed05880d4245e486481f73fcb4

Initial workflow commit: edcbd980686a739b1c8b3a98aa575399644f5a0d

Runner: ubuntu-24.04

GitHub Actions checkout: actions/checkout@v4

Git version observed in CI: 2.56.1

Docker Client version: 28.0.4

Docker Server version: 28.0.4

Docker API version: 1.48

curl version: 8.5.0

Git version: 2.56.1

Successful CI checkout commit: b501b58c70928e6e08ec132976dfeef3cf006fd2
PR branch commit tested: edcbd980686a739b1c8b3a98aa575399644f5a0d
No deployment credentials or application secrets are required. The workflow does not publish Docker images or deploy infrastructure.

