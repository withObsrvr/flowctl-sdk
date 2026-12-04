# Contract Events Processor

Standalone Flowctl processor that extracts contract events from Stellar ledgers.

## Container image

The published image is available from Docker Hub:

```sh
docker pull withobsrvr/contract-events-processor:v0.1.7
```

Run it with the Stellar network passphrase and expose its gRPC and health ports:

```sh
docker run --rm \
  -e NETWORK_PASSPHRASE="Public Global Stellar Network ; September 2015" \
  -p 50051:50051 \
  -p 8088:8088 \
  withobsrvr/contract-events-processor:v0.1.7
```

The image can also be built locally from this directory:

```sh
docker build -t contract-events-processor:dev .
```

Pushing a `v*` Git tag publishes a versioned image and updates the `latest` tag. The `Publish Contract Events Processor` workflow can also publish a manually selected image tag. Configure the repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` for workflow publishing.

Configuration is provided through environment variables. `NETWORK_PASSPHRASE` is required; `PORT`, `HEALTH_PORT`, `COMPONENT_ID`, and the Flowctl integration variables are optional.
