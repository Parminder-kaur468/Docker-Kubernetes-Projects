# Detailed Step-by-Step Procedure: Docker and Kubernetes

> Local learning lab only; no cluster deployment is claimed. On an 8 GB machine, start with one small local cluster and close other heavy applications. Do not expose the Kubernetes API publicly.

## 1. Install and verify prerequisites
Install Docker Engine/Desktop, kubectl and kind using their official OS-specific instructions:
    
    docker version
    docker info
    kubectl version --client
    kind version
    free -h
    df -h

## 2. Clone and inspect this repository
    
    git clone https://github.com/Parminder-kaur468/Docker-Kubernetes-Projects.git
    cd Docker-Kubernetes-Projects
    find . -maxdepth 3 -type f -print | sort
    sed -n '1,240p' k8s/deployment.yaml

## 3. Run the sample container
    
    docker run -d --name portfolio-nginx -p 8080:8080 nginxinc/nginx-unprivileged:1.27-alpine
    docker ps
    curl -I http://127.0.0.1:8080
    docker logs portfolio-nginx
    docker inspect portfolio-nginx
    docker rm -f portfolio-nginx

This image runs unprivileged and listens on port 8080 in the container.

## 4. Create a local Kubernetes cluster
    
    kind create cluster --name portfolio-lab
    kubectl cluster-info --context kind-portfolio-lab
    kubectl get nodes -o wide
    kubectl config current-context

If it fails, check Docker is running and free memory is available. Avoid creating multiple clusters on a constrained machine.

## 5. Validate and deploy manifest
    
    kubectl apply --dry-run=client -f k8s/deployment.yaml
    kubectl apply -f k8s/deployment.yaml
    kubectl get deployments
    kubectl get pods -o wide
    kubectl rollout status deployment/nginx

If the Deployment name differs, use the actual name from kubectl get deployments in later commands.

## 6. Inspect workload
    
    kubectl describe deployment nginx
    kubectl get pods --show-labels
    kubectl describe pod POD_NAME
    kubectl logs POD_NAME

Check probes, image pull status, labels, resource requests/limits and events.

## 7. Expose service locally
    
    kubectl expose deployment nginx --name=nginx-service --port=80 --target-port=8080 --type=ClusterIP
    kubectl get service nginx-service
    kubectl port-forward service/nginx-service 8080:80

In another terminal:
    
    curl -I http://127.0.0.1:8080

Stop port-forward with Ctrl+C.

## 8. Scale and inspect rollout
    
    kubectl scale deployment/nginx --replicas=2
    kubectl get pods -o wide
    kubectl rollout status deployment/nginx
    kubectl rollout history deployment/nginx
    kubectl scale deployment/nginx --replicas=1

## 9. Troubleshoot
    
    kubectl get events --sort-by=.metadata.creationTimestamp
    kubectl get pods
    kubectl describe pod POD_NAME
    kubectl logs POD_NAME
    kubectl logs POD_NAME --previous
    docker ps -a

Common causes: image pull failures, incorrect ports/selectors, failed probes, resource pressure and YAML indentation.

## 10. Security and cleanup
Use non-root images, pinned image versions/digests, dropped Linux capabilities, read-only filesystems where compatible, resource limits, restricted RBAC and Kubernetes Secrets. Do not hardcode secrets or expose NodePort/LoadBalancer services unnecessarily.

Clean up:
    
    kubectl delete service nginx-service --ignore-not-found
    kubectl delete -f k8s/deployment.yaml
    kind delete cluster --name portfolio-lab
    kind get clusters
    docker system df

Avoid docker system prune -a unless you understand its effect on unused images and cache.
