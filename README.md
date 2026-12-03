# Mohamed Ashraf

**DevOps & Platform Engineer**

I build and operate AWS and Kubernetes platforms. I use Terraform and Ansible to automate infrastructure and GitOps to make deployments repeatable.

[View my portfolio](https://moashraf259.github.io/Portfolio/)

## Selected DevOps work

### GitOps for data services

I connected GitLab CI/CD, Helm, and Argo CD to deploy Airflow, RabbitMQ, and the Crunchy Postgres Operator on Kubernetes.

```mermaid
flowchart LR
    CI[GitLab CI] -->|updates image tag| HELM[Helm repo]
    HELM -->|desired state| CD[Argo CD]
    CD -->|reconciles| K8S[Kubernetes]
```

- **Kubernetes provisioning** — Wrote Ansible playbooks for highly available clusters with Linux and Windows workers, load-balanced control planes, and ingress routing.
- **GPU container delivery** — Built GitHub Actions pipelines that package GPU-enabled Ollama images with Docker Buildx, run GPU smoke tests, and publish to GitHub Container Registry.
- **Observability** — Set up a highly available Elastic Stack with Beats, Heartbeat health checks, index lifecycle policies, and Kibana dashboards.

## Toolchain

| Area | Tools |
| --- | --- |
| Cloud and containers | AWS, Amazon EKS, Kubernetes, Docker |
| Infrastructure automation | Terraform, Terragrunt, Ansible |
| CI/CD and GitOps | GitHub Actions, GitLab CI/CD, Jenkins, Argo CD, Helm |
| Observability | Elastic Stack, Prometheus, Grafana |

## Engineering background

My embedded background includes automotive diagnostics and real-time firmware. [Explore my STM32 and FreeRTOS project](https://github.com/MoAshraf259/ARM_M4_FreeRTOS_RTC).
