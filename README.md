# Sami Hajji

**DevOps | Platform Engineer** · Kubernetes · Azure · AWS · Terraform · GitOps

I build and troubleshoot Kubernetes platforms, from cloud infrastructure and GitOps delivery down to CNI networking, Linux and the control plane. After a DevOps internship running Kubernetes for production-style applications, I built a private platform on Azure where no workload holds a single secret. Now I'm learning how to put a developer portal on top of it all.

I like understanding a technology before I build around it, and I back every conclusion with evidence from the live system, not with a green `terraform apply`.

Nablus, Palestine · open to remote work and relocation

## What I've built

### [Azure platform on AKS, with no secrets anywhere](https://github.com/samihajji/azure-aks-platform)
*November – December 2026*

- A private AKS cluster on Bring Your Own CNI with upstream **Cilium** (eBPF kube-proxy replacement, WireGuard, Hubble), all in **Terraform**, reachable only through Azure Bastion.
- A Day-0 install handed from Terraform to **Argo CD** self-management, using the same values files, with nothing reinstalled.
- Ingress on **Cilium's Gateway API** with Let's Encrypt wildcards (cert-manager DNS-01) and ExternalDNS on Azure DNS.
- **One Entra workload identity per workload**, created from Git by Azure Service Operator, so the OpenTelemetry Astronomy Shop runs on Azure Managed Redis, PostgreSQL and Event Hubs with no passwords, keys or connection strings.
- Secretless CI/CD: GitHub Actions with OIDC, SHA-tagged images in ACR, and promotion as a reviewed Git commit.

Before building it, I spent a whole phase on a disposable sandbox to learn upstream Cilium and eBPF on AKS: VXLAN on the wire, BPF maps, policy by identity, and replacing kube-proxy. Both phases are documented in the same repository.

### [Secure image processor on AWS, delivered through GitOps](https://github.com/orgs/image-processor-demo/repositories)
*December 2025 – January 2026*

A React front end and a Python Lambda behind one CloudFront distribution, with a private S3 bucket (Origin Access Control) and an API only CloudFront can call. Three repositories (app, versioned Terraform modules, live environments), artifact-driven GitHub Actions pipelines, and OIDC federation instead of stored AWS keys.

## Experience

**DevOps Intern, Foothill Technology Solutions, LLC** · June – September 2026

The sole DevOps intern in an 11-person engineering cohort, selected from a ~300-participant Boot.dev program.

- Built and operated multi-node Kubernetes environments with Helm, Argo CD, Envoy Gateway, Sealed Secrets, cert-manager and kube-prometheus-stack.
- Wrote reusable Helm charts and ran GitOps delivery with sync waves, self-heal, pruning, ignoreDifferences and Server-Side Apply.
- Troubleshot real cluster incidents: control-plane availability, kubelet and container failures, storage permissions, DNS and service connectivity.

## Learning now

An on-prem **internal developer platform**, with **Backstage** at the centre:

1. A service catalog.
2. Software templates for everyday operational tasks on Kubernetes.
3. Every platform tool integrated into Backstage, behind **Keycloak** OIDC sign-in and RBAC, instead of a separate UI and login per tool.

Around it: **Proxmox VE** for the machines, **Tekton** for CI, **Zot** as the registry and **Kyverno** for policy.

## Stack

| Area | Technologies |
|---|---|
| Cloud | Azure (AKS, Entra ID, Workload ID, Bastion, ACR, Managed Redis, PostgreSQL Flexible Server, Event Hubs), AWS (CloudFront, S3, Lambda, API Gateway, IAM) |
| Infrastructure as Code | Terraform (azurerm, AzAPI, AWS), remote state, versioned modules |
| Kubernetes | Kubernetes, AKS, Helm, containerd, kubeadm |
| Networking | Cilium, eBPF, Hubble, Gateway API, Envoy Gateway, WireGuard, Linux networking |
| GitOps and CI/CD | Argo CD, GitHub Actions with OIDC |
| Identity and security | Entra Workload ID, Azure Service Operator, cert-manager, Sealed Secrets, Gitleaks, Checkov, tfsec |
| Observability | Prometheus, Grafana, OpenTelemetry, Jaeger, Hubble |
| Languages | Bash, Go, Python, TypeScript, HCL, YAML |
| Learning | Backstage, Keycloak, Proxmox VE, Tekton, Kyverno, Zot |

**Certifications:** CKA preparation course completed (Udemy, 2026; exam not taken yet) · Introduction to Linux, LFS101 (The Linux Foundation)

**Education:** B.E. in Computer Engineering, An-Najah National University (2025)

## Get in touch

[Portfolio](https://samihajji.github.io) · [LinkedIn](https://www.linkedin.com/in/samihajji/) · [Email](mailto:samimassoud67@gmail.com)
