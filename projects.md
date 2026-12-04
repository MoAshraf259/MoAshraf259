# Project notes

## Azure GPU platform

I run AI workloads on Kubernetes with NVIDIA A100 GPUs in Azure. When a GPU pod won't start, I check scheduling, resource requests, and driver compatibility.

## Self-hosted GitLab CI

I maintain self-hosted GitLab runners on Kubernetes. The pipelines build container images and run SonarQube and security checks. Releases go through Helm and Argo CD.

## Amazon EKS releases

I supported production releases on EKS with Helm and Argo CD. I checked rollout status, pod events, and Services when a deployment failed.

## Elastic Stack monitoring

I set up a multi-node Elasticsearch deployment with Beats for collection, Heartbeat for availability checks, and Kibana dashboards. I used index lifecycle policies to manage retention.

[More projects in my portfolio](https://moashraf259.github.io/Portfolio/#projects)
