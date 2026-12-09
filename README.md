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


DevOps Assessment: Vote Docker Image Smoke Test
Overview

This assessment adds a GitHub Actions pull-request check to verify that the Vote application's Docker image builds successfully, starts in a container, and serves its root page with HTTP 200.

Workflow: .github/workflows/vote-smoke.yml
Implementation

The workflow runs on pull_request using a GitHub-hosted ubuntu-24.04 runner.

It performs the following steps:

    Checks out the pull request code.
    Builds the existing ./vote/Dockerfile using ./vote as the build context.
    Builds the Dockerfile's default final application image.
    Starts a container from the newly built image.
    Maps container port 80 to host port 18080.
    Sends an HTTP GET request to /.
    Retries up to 30 times while the application starts.
    Passes only when HTTP 200 is received.
    Prints container logs on failure.
    Removes the test container after execution.

The job fails if the container exits unexpectedly or HTTP 200 is not received within the retry window.
Test Results

Status: PASSED

View successful GitHub Actions run

Observed output:

Attempt 1/30: HTTP 000
PASS: Vote application returned HTTP 200

The first request did not receive an HTTP response because the application was still starting.

The retry mechanism allowed the application to become ready and successfully return HTTP 200.
How to Rerun

GitHub Actions:

Open the Actions tab, select "Vote Image Smoke Test", and rerun the job.

Alternatively, push another commit to the open pull request.

Local Docker test:

Run the following commands from the repository root:

docker build -t vote-smoke -f ./vote/Dockerfile ./vote

docker run -d --name vote-test -p 127.0.0.1:18080:80 vote-smoke

curl -i http://127.0.0.1:18080/

docker logs vote-test

docker rm -f vote-test

The HTTP request should return status 200. Retry the request if the application is still starting.
Limitations

This smoke test verifies only that the Vote application starts and serves its root page.

It does not test vote submission, Redis connectivity, or the complete application stack.
Security

The workflow:

    Uses the pull_request trigger.
    Requires only contents: read permission.
    Requires no application secrets.
    Does not publish Docker images.
    Does not deploy external infrastructure.
    Removes the test container after execution.

Assessment Details

Assessment baseline:

63e9150ca17af4ed05880d4245e486481f73fcb4

Initial workflow commit:

edcbd980686a739b1c8b3a98aa575399644f5a0d

Verified PR branch commit:

529d8c0 (short SHA at the verified run)

Successful CI checkout commit:

1f560374d70ffc5030f7818ad141c61b3add5bfa

The CI checkout commit represents GitHub's temporary pull-request merge revision.
Tool Versions
Tool	Version
Runner	ubuntu-24.04
Docker Client	28.0.4
Docker Server	28.0.4
Docker API	1.48
curl	8.5.0
Git	2.56.1
Checkout Action	actions/checkout@v4
Submission Links

Pull Request: https://github.com/Manahil-c/example-voting-app/pull/1
Successful CI Run: https://github.com/Manahil-c/example-voting-app/actions/runs/48114433904



