# Project notes

[Back to my GitHub profile](https://github.com/MoAshraf259)

## Azure GPU platform

I operate Kubernetes on Azure NVIDIA A100 infrastructure for AI workloads, including JupyterHub and LiveKit. For a GPU pod that stays Pending, I check the scheduling events and resource requests. I also check NVIDIA driver and CUDA compatibility when jobs can't use the GPU.

## Self-hosted GitLab CI

I maintain self-hosted GitLab and its Kubernetes-executor runners, including job tags, runner isolation, and scheduled backups. I built pipelines for container builds, SonarQube checks, and security scans. Helm defines what gets deployed, and Argo CD syncs it to Kubernetes.

```mermaid
flowchart LR
    CI["GitLab CI"] --> BUILD["Build image and run checks"]
    BUILD --> HELM["Helm release config"]
    HELM --> ARGO["Argo CD"]
    ARGO --> K8S["Kubernetes"]
```

## Amazon EKS releases

I supported production EKS deployments with Helm and Argo CD. When a rollout failed, I used pod events and Service checks to narrow down whether the problem came from the workload or its configuration. I also supported Airflow, RabbitMQ, and PostgreSQL workloads across Kubernetes environments.

## AWS GPU infrastructure

I used Terraform to provision VPC networking, GPU EC2 instances, and EBS storage. SSM scheduled the instances to start and stop. A separate GitHub Actions pipeline built CUDA-enabled Ollama images with Docker Buildx, checked GPU access with `nvidia-smi`, and published versioned images to GHCR.

## NGINX Plus rollout

I coordinated NGINX Plus and agent upgrades across staging, production, and disaster recovery. I onboarded instances into NGINX Instance Manager and worked on TLS, Entra ID sign-in, and the metrics used for dashboards.

## Elastic Stack monitoring

I set up a highly available Elasticsearch deployment with Filebeat for logs, Metricbeat for host metrics, Heartbeat for endpoint checks, and Elastic APM for Django. I configured index lifecycle policies for retention and used Kibana to bring the telemetry together.

## Self-managed Kubernetes

I wrote Ansible playbooks to bootstrap highly available control planes and join Linux and Windows workers. The setup included a load-balanced Kubernetes API and NGINX Ingress for application traffic.
