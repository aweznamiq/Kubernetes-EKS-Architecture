## Phase 2: Kubernetes Deployments

Created a Kubernetes Deployment using NGINX.

Features:
- 3 replicas
- Self-healing
- Scaling

Commands Used:
- kubectl apply
- kubectl get deployments
- kubectl delete pod
- kubectl scale deployment

Purpose:
Learn how Kubernetes manages application availability and scaling.

## Phase 3: Kubernetes Services

Created a Kubernetes Service to expose application Pods.

Service Type:
- ClusterIP

Features:
- Stable endpoint
- Load balancing across Pods
- Service discovery

Commands Used:
- kubectl apply
- kubectl get services
- kubectl get endpoints
- kubectl describe service

Purpose:
Provide stable networking for Pods managed by Deployments.

## Phase 4: NodePort Service

Created a Kubernetes NodePort Service.

Configuration:
- Service Type: NodePort
- External Port: 30080

Purpose:
Expose Kubernetes applications outside the cluster for browser access and testing.

## Phase 5: ConfigMaps

Created a Kubernetes ConfigMap for application configuration.

Purpose:
Store application settings separately from container images.

Benefits:
- Centralized configuration
- Environment customization
- Separation of code and configuration

## Phase 6: Kubernetes Secrets

Created Kubernetes Secrets for sensitive application data.

Features:
- Secret storage
- Base64 encoded values
- Secure application configuration

Purpose:
Protect credentials and sensitive information from being hardcoded into manifests.

## Phase 7: Helm

Installed and managed Kubernetes applications using Helm.

Commands Used:
- helm repo add
- helm repo update
- helm search repo
- helm install
- helm list

Purpose:
Learn package management and application deployment in Kubernetes.
## Helm Deployment

Installed an NGINX application using Helm.

Commands Used:
- helm repo add
- helm repo update
- helm install
- helm list
- helm uninstall

Purpose:
Learn Kubernetes package management and application deployment using Helm charts.