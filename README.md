# OpenSearch on Kubernetes

This repository contains Kubernetes manifests for deploying OpenSearch on a managed Kubernetes cluster using a production-style architecture.

The configuration is designed to demonstrate practical Kubernetes concepts such as workload separation, service exposure, and resource tuning for stateful applications.

## Architecture

- 1 OpenSearch master node (StatefulSet)
- 2 OpenSearch data nodes (Deployment)
- OpenSearch Dashboard exposed via LoadBalancer
- Dedicated Kubernetes namespace (`opensearch`)

## Kubernetes Resources Used

- StatefulSet for the master node to ensure stable identity
- Deployment for scalable data nodes
- ClusterIP service for internal OpenSearch communication
- LoadBalancer service for external dashboard access

## Configuration Details

- JVM memory tuned for small Kubernetes nodes
- CPU and memory requests/limits defined for stability
- Security plugin disabled for simplified access during demonstration
- Compatible with managed Kubernetes platforms (e.g., Civo K3s, AWS EKS)

## Deployment

```bash
kubectl create namespace opensearch
kubectl apply -f .

