# OpenSearch Deployment on Kubernetes

This repository contains Kubernetes manifests for deploying **OpenSearch** and **OpenSearch Dashboards** on a managed Kubernetes cluster.

The setup is designed to demonstrate practical Kubernetes deployment knowledge, service exposure, and DevOps best practices in a simple and reliable way.

---

## Overview

- OpenSearch is deployed on Kubernetes using standard manifests
- OpenSearch Dashboards is exposed publicly using a LoadBalancer service
- The configuration is suitable for cloud-managed Kubernetes platforms such as **AWS EKS**
- Security is disabled for simplicity and demonstration purposes

---

## Kubernetes Resources Used

- **Deployment**
  - OpenSearch (single-node mode for stability)
  - OpenSearch Dashboards

- **Services**
  - ClusterIP service for internal OpenSearch access
  - LoadBalancer service for public dashboard access

- **Namespace**
  - All resources run inside a dedicated `opensearch` namespace

---

---

## Configuration Highlights

- OpenSearch runs in `single-node` mode to ensure stable startup
- JVM memory and resource limits are defined for cloud environments
- OpenSearch security plugins are disabled for easier access during demo
- Dashboard connects to OpenSearch using internal Kubernetes service

---

## Deployment Steps

```bash
kubectl apply -f opensearch-master.yaml
kubectl apply -f opensearch-service.yaml
kubectl apply -f opensearch-data.yaml
kubectl apply -f dashboard.yaml
kubectl apply -f dashboard-service.yaml


