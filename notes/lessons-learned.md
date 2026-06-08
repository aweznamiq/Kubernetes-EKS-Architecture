## Kubernetes Deployment Learnings

- Deployments manage Pods
- Deployments provide self-healing
- Deployments support scaling
- Kubernetes automatically replaces failed Pods
- Desired state is continuously enforced

## Kubernetes Service Learnings

- Services provide stable network access to Pods
- Services use selectors to find matching Pods
- ClusterIP services are internal to the cluster
- Services load balance traffic across Pods
- Service discovery is built into Kubernetes

## Kubernetes NodePort Learnings

- NodePort exposes applications outside the cluster
- Services can route traffic to multiple Pods
- Kubernetes networking abstracts Pod IP changes
- NodePort is useful for development and testing

### Ingress Controller Challenge

Attempted to deploy the NGINX Ingress Controller.

Observed Issues:
- Admission webhook image pull failures
- Intermittent local Kubernetes API connectivity issues
- Docker Desktop Kubernetes instability

Learning Outcome:
- Understood Ingress architecture
- Troubleshot admission webhooks
- Investigated image pull and cluster health issues

## ConfigMap Learnings

- ConfigMaps store non-sensitive configuration
- Configuration should be separated from application images
- ConfigMaps support environment-specific settings
- Kubernetes provides centralized configuration management

## Kubernetes Secret Learnings

- Secrets store sensitive data
- Secrets should replace hardcoded credentials
- Secret values are Base64 encoded
- Deployments can consume Secrets securely
- Configuration and credentials should be managed separately

## Helm Learnings
Helm is the package manager for Kubernetes
Helm Charts package multiple Kubernetes resources together
Helm simplifies application deployment and management
Helm enables repeatable and standardized deployments
Applications can be installed, upgraded, and removed using simple Helm commands

## Kubernetes Troubleshooting Learnings

* Cluster health should always be verified before troubleshooting workloads
* Image pull failures can prevent controllers from starting
* Admission webhooks are critical dependencies for some Kubernetes controllers
* Kubernetes troubleshooting is a core engineering skill
* Understanding failure scenarios is as valuable as successful deployments
