# Hi, I'm Modupe

**DevOps / Platform Engineer: private cloud, image pipelines, Kubernetes, Terraform**

I build and run the platform layer: machine images, infrastructure as code,
Kubernetes and the pipelines that tie them together.

- Build VM image pipelines with Packer, Ansible and GitHub Actions
- Write and test Terraform modules for private and public cloud
- Troubleshoot Kubernetes clusters, node bootstrapping and autoscaling
- Automate backups and write recovery and failover runbooks

Most of my professional work lives in private repositories. The projects
below are personal labs, built from scratch to show how I work.

## Projects

| Project | What it shows | Status |
| --- | --- | --- |
| [`terraform-aws-platform`](https://github.com/dupsy-hub/terraform-aws-platform) | Four tested AWS modules (VPC, compute, ECS Fargate, observability); CI with plans via GitHub OIDC; Terratest against real AWS | v1.0.0 |
| [`golden-image-factory`](https://github.com/dupsy-hub/golden-image-factory) | Hardened AWS images with Packer and Ansible; goss tests; a gate that blocks fixable vulnerabilities; signed SBOMs; no stored AWS keys | v1.0.0 |
| [`gitops-k8s-platform`](https://github.com/dupsy-hub/gitops-k8s-platform) | Kubernetes platform run by Argo CD from Git; secrets in a vault; HTTPS; Prometheus and Grafana; gradual releases that roll back by themselves; the whole platform rebuilt and tested on pull requests that change it | v1.0.0 |
| [`homelab-private-cloud`](https://github.com/dupsy-hub/homelab-private-cloud) | Proxmox private cloud with Terraform and Ansible, built and tested inside GitHub Actions for $0; single sign-on with Authentik for Grafana and Proxmox itself; firewall that also covers Docker | v1.0.0 |
| [`restore-verify`](https://github.com/dupsy-hub/restore-verify) | Go tool that proves PostgreSQL backups restore, not just that they ran: pg_dump and pgBackRest restored into a throwaway database and checked, restore time and data loss measured, a point-in-time rescue after a staged DELETE, five broken backups caught, Grafana dashboard | v1.0.0 |
| `db-ha-dr-lab` | Database high availability with failover drills and runbooks | Planned |

Earlier work: [Terraform modules for Azure](https://github.com/dupsy-hub?tab=repositories&q=terraform-azure).

## Tech

![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![Packer](https://img.shields.io/badge/Packer-02A8EF?logo=packer&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E)
![Azure](https://img.shields.io/badge/Azure-0078D4)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?logo=proxmox&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)

Also: Apache CloudStack, cloud-init, Jenkins, HAProxy, OPNsense, Authentik
(SAML, OIDC), Ceph, Proxmox Backup Server, MySQL, PostgreSQL, SigNoz,
Amazon CloudWatch.

## Find me

<!-- TODO: add your LinkedIn URL, blog and certifications -->
- LinkedIn: _coming soon_
