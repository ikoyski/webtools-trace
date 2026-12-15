# webtools-trace

`webtools-trace` provides a simple way to deploy and run the [Zipkin](https://zipkin.io/) distributed tracing server.

## Getting Started

### Running on Localhost (JAR)

1. Download and install Zipkin:
   ```bash
   curl -sSL https://zipkin.io/quickstart.sh | bash -s
   ```

2. Run the server:
   ```bash
   java -jar -Dserver.port=8087 zipkin.jar
   ```

3. Access the Zipkin UI in your browser:
   [http://localhost:8087/zipkin/](http://localhost:8087/zipkin/)

### Running with Docker

Run the official Zipkin image:
```bash
docker run -d -p 8187:9411 openzipkin/zipkin:latest
```
The UI will be available at `http://localhost:8187`.

### Running on Kubernetes (K8s)

You can deploy the server using the provided manifest:

1. Login to the Kubernetes host.
2. Clone this repository.
3. Navigate to the `webtools-trace` directory.
4. Apply the deployment:
   ```bash
   kubectl apply -f Deploy-webtools-trace-private.yaml
   ```

Alternatively, use the Jenkins pipeline provided in the `Jenkinsfile`.

## Homelab deployment context

This repository contains Zipkin deployment/packaging examples. The current homelab util-pve Compose definition runs the upstream `openzipkin/zipkin` image directly; this repository is not the authoritative Compose definition for that live container.

Current homelab deployment definition: `ikoyski/myhomelab`, `pve/util-pve/docker-compose.yaml` and `pve/util-pve/README.md`. Confirm the actual live host before changing the tracing service.

This repository owns application source and tests. The private homelab repository owns the deployment definition, host assignment, mounts, ingress and operational status. Read `ikoyski/myhomelab/docs/agent-start-here.md` and `docs/repository-catalog.md` there before changing deployment behavior. If the private repository is unavailable, do not guess internal hostnames, addresses, ports, mount paths, secrets or live health. Keep private homelab configuration, credentials, host allowlists, certificates and tunnel tokens out of this repository.
