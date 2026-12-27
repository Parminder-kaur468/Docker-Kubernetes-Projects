# Docker and Kubernetes — Step-by-Step Implementation

> This is a local learning workflow; it does not mean a cluster is already deployed. With an 8 GB machine, use one small local node and close other workloads. Install tools from official sources and do not expose the Kubernetes API publicly.

## Contents
1. Architecture
2. Prerequisites
3. Verify Docker
4. Run a container
5. Create local Kubernetes cluster
6. Deploy sample manifest
7. Expose and scale service
8. Troubleshooting and security
9. Cleanup

## 1. Architecture
Source code → container image → Kubernetes Deployment → Pods → Service. Production extensions include image scanning, registry, ingress/TLS, RBAC, secrets, monitoring and resource policies.

## 2. Prerequisites
Supported OS, Docker Engine/Desktop, kubectl, kind, Git and free RAM/disk. Check your machine capacity before starting.

## 3. Verify Docker
Install Docker using the official instructions for your OS:
    
    docker version
    docker info
    docker run --rm hello-world

On shared hosts, Docker group membership is effectively root-level access; do not grant it casually.

## 4. Run a container
    
    git clone https://github.com/Parminder-kaur468/Docker-Kubernetes-Projects.git
    cd Docker-Kubernetes-Projects
    docker run -d --name portfolio-nginx -p 8080:8080 nginxinc/nginx-unprivileged:1.27-alpine
    docker ps
    curl -I http://localhost:8080
    docker logs portfolio-nginx
    docker rm -f portfolio-nginx

This unprivileged Nginx image listens on container port 8080.

## 5. Create local Kubernetes cluster
Install kubectl and kind from their official documentation, then verify:
    
    kubectl version --client
    kind version
    docker info
    kind create cluster --name portfolio-lab
    kubectl cluster-info --context kind-portfolio-lab
    kubectl get nodes -o wide

## 6. Deploy sample manifest
Inspect before applying:
    
    sed -n '1,240p' k8s/deployment.yaml
    kubectl apply --dry-run=client -f k8s/deployment.yaml
    kubectl apply -f k8s/deployment.yaml
    kubectl get deployments,pods
    kubectl rollout status deployment/nginx

If the resource name differs, use the name returned by kubectl get deployments.

## 7. Expose and scale service
Create a local ClusterIP service; selectors must match the Deployment labels:
    
    kubectl expose deployment nginx --name=nginx-service --port=80 --target-port=8080 --type=ClusterIP
    kubectl get service nginx-service
    kubectl port-forward service/nginx-service 8080:80

In another terminal:
    
    curl -I http://127.0.0.1:8080

Stop port-forward with Ctrl+C. Scale and inspect:
    
    kubectl scale deployment/nginx --replicas=2
    kubectl get pods -o wide
    kubectl rollout history deployment/nginx
    kubectl describe deployment nginx

## 8. Troubleshooting and security
Useful diagnostics:
    
    kubectl get events --sort-by=.metadata.creationTimestamp
    kubectl describe pod POD_NAME
    kubectl logs POD_NAME
    kubectl logs POD_NAME --previous
    kubectl top nodes
    kubectl top pods

Metrics commands require Metrics Server. Investigate image pull errors, crash loops, probe failures, resource limits and label selectors. Use non-root images, pinned versions/digests, resource requests/limits, dropped capabilities, read-only filesystems, restricted RBAC and encrypted secrets. Never commit secret values.

## 9. Cleanup
    
    kubectl delete service nginx-service --ignore-not-found
    kubectl delete -f k8s/deployment.yaml
    kind delete cluster --name portfolio-lab
    docker system df

Use docker system prune only after reviewing its impact; it removes unused build/cache resources.
