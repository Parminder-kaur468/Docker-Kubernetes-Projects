# Docker & Kubernetes — Implementation Guide

## Objective
Package a small application as a container, run it locally, then deploy it to a disposable Kubernetes cluster.

## Requirements
- Docker Engine or Docker Desktop.
- kubectl and a local cluster such as kind or minikube.
- Sample application with a health endpoint.
- Container registry account only if publishing an image.

## Implementation sequence
1. Create a minimal application and document its test command.
2. Write a Dockerfile using a trusted base image, pinned versions and a non-root runtime user.
3. Build and run locally; verify health endpoint and logs.
4. Scan the image and dependencies for known vulnerabilities.
5. Start a local cluster using kind or minikube.
6. Apply the example Deployment and Service manifests.
7. Verify rollout, Pods, Service endpoints, events and application logs.
8. Add resource requests/limits, probes and a non-root security context.
9. Optionally add an Ingress/Gateway and TLS in the local lab.
10. Delete the lab cluster and local images when finished.

## Useful commands
- docker build -t demo-app:local .
- docker run --rm -p 8080:8080 demo-app:local
- kubectl apply -f k8s/
- kubectl get deployments,pods,services
- kubectl rollout status deployment/demo-app
- kubectl logs deployment/demo-app
- kubectl delete -f k8s/

Adapt image name, application port and health path to the application.

## Validation
Confirm non-root execution, probe behavior, resource limits, Service routing and image scan results.

## Safety
Do not commit registry credentials, Kubernetes secrets, kubeconfig files or production manifests. This is a starter lab; no cluster deployment is claimed.