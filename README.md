# GitOps Deployment Demo

A small Node.js HTTP application accompanied by Kubernetes/OpenShift deployment resources. The repository is intended as a compact playground for container delivery and cluster deployment concepts.

## Application

The Node.js server listens on port `8080` and serves a simple status page referencing Argo CD, Tekton, and Ansible.

## Deployment resources

The `k8s/` directory contains:

- Kubernetes Deployment
- Kubernetes Service
- OpenShift Route
- Helm chart directory
- An Ansible directory

## Run locally

```bash
npm start
```

## Scope and status

This repository demonstrates the application and deployment-manifest side of a DevOps exercise. The presence of manifests or tool names in the application page should not be interpreted as proof that a complete automated GitOps pipeline is currently running.

## Technologies

Node.js · Docker · Kubernetes · OpenShift · Helm · Argo CD · Tekton · Ansible
