# Docker and Kubernetes — Containerization and Orchestration

> **Project status:** Starter Kubernetes manifest and documentation are committed. No image build, cluster deployment, or production rollout is claimed.

## Table of Contents
- [Project Overview](#project-overview)
- [Architecture Overview](#architecture-overview)
- [Prerequisites](#prerequisites)
- [Application and Docker Build](#application-and-docker-build)
- [Local Container Validation](#local-container-validation)
- [Kubernetes Environment Setup](#kubernetes-environment-setup)
- [Deployment and Service Configuration](#deployment-and-service-configuration)
- [Health Checks and Resource Controls](#health-checks-and-resource-controls)
- [Security Best Practices](#security-best-practices)
- [Monitoring and Troubleshooting](#monitoring-and-troubleshooting)
- [Cleanup](#cleanup)
- [Repository Contents](#repository-contents)
- [Project Status](#project-status)
- [Contributing](#contributing)

## Project Overview
Package an application into a container, validate it locally, and deploy it to a disposable Kubernetes cluster. The included Deployment example uses a non-root image and restrictive pod security settings.

## Architecture Overview
~~~mermaid
flowchart TD
 SRC[Application Source] --> DOCKER[Dockerfile]
 DOCKER --> IMG[Container Image]
 IMG --> REG[Optional Registry]
 REG --> K8S[Kubernetes Cluster]
 K8S --> DEP[Deployment]
 DEP --> POD[Application Pods]
 POD --> SVC[Service]
 SVC --> CLIENT[Internal Client]
 POD --> PROBE[Readiness and Liveness]
~~~
See [architecture diagram source](docs/architecture-diagram.mmd).

## Prerequisites
Docker Engine/Desktop, kubectl, disposable kind or minikube cluster, sample app with health endpoint, Git, and optional registry account.

## Application and Docker Build
Create a small app, document its test command, use a trusted pinned base image, run as non-root, avoid copying secrets, and add .dockerignore.

~~~bash
docker build -t demo-app:local .
docker image inspect demo-app:local
~~~

The included Kubernetes manifest currently references an nginx unprivileged image; adapt it to the app you actually build.

## Local Container Validation
~~~bash
docker run --rm -p 8080:8080 demo-app:local
docker ps
docker logs <container_id>
~~~
Adjust ports to the application. Verify HTTP response, logs, non-root execution, and graceful shutdown. Scan image/dependencies before publishing.

## Kubernetes Environment Setup
Install kind or minikube using official instructions, then verify client, context, and nodes:

~~~bash
kubectl version --client
kubectl config current-context
kubectl get nodes -o wide
~~~

Confirm the active context is your disposable local cluster.

## Deployment and Service Configuration
Review the manifest and apply:

~~~bash
kubectl apply --dry-run=client -f k8s/deployment.yaml
kubectl apply -f k8s/deployment.yaml
kubectl get deployments,pods,services
kubectl rollout status deployment/<deployment-name>
~~~

Add a Service manifest for your application; a Deployment alone does not expose it externally.

## Health Checks and Resource Controls
Match probes to a real endpoint, size CPU/memory requests and limits, and review security context, filesystem mounts, capabilities, and service-account permissions.

~~~bash
kubectl describe pods
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl logs deployment/<deployment-name>
kubectl top pods
~~~

kubectl top requires Metrics Server.

## Security Best Practices
Run non-root, drop capabilities, pin and scan images, protect Kubernetes Secrets, use least-privilege RBAC, consider NetworkPolicies, set resource limits, and avoid privileged containers.

## Monitoring and Troubleshooting
| Symptom | Checks |
|---|---|
| ImagePullBackOff | Image/tag, registry access, imagePullSecrets |
| CrashLoopBackOff | Logs, command/args, probes, configuration |
| Pending Pod | Node capacity, requests, taints, PVCs |
| Service unreachable | Selectors, ports, endpoints, NetworkPolicy |
| Probe failures | Correct path/port and startup timing |

## Cleanup
~~~bash
kubectl delete -f k8s/
~~~
Delete only lab resources and remove the local cluster using the selected tool's documented command.

## Repository Contents
- [Implementation guide](docs/implementation-guide.md)
- [Architecture diagram](docs/architecture-diagram.mmd)
- [Portfolio page](docs/index.html)
- [Kubernetes Deployment](k8s/deployment.yaml)

## Project Status
Manifest and documentation are committed. Image build, local runtime, cluster deployment, scanning, and functional tests remain to be performed and recorded.

## Contributing
Use feature branches and pull requests. Include reproducible steps and sanitized output; never commit kubeconfig or secrets.
