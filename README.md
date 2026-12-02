<h1 align="center">Abdullah Sameh</h1>

<p align="center">
  <b>DevOps Engineer · AWS · Kubernetes · GitOps</b><br/>
  I turn fragile, manual setups into automated, repeatable infrastructure.
</p>

<p align="center">
  <a href="https://abdullahsameh.tech"><img src="https://img.shields.io/badge/Website-abdullahsameh.tech-0A0A0A?style=for-the-badge" alt="Website"/></a>
  <a href="https://www.linkedin.com/in/abdullah-sameh-devops/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="https://www.credly.com/users/abdullah-sameh404"><img src="https://img.shields.io/badge/Credly-2x_AWS_Certified-FF6B00?style=for-the-badge&logo=credly&logoColor=white" alt="Credly"/></a>
  <a href="mailto:abdullah.sameh40404@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

## About

- 🎓 Computer Science student at Minoufia University, Egypt
- ☁️ AWS Certified Solutions Architect – Associate and Cloud Practitioner
- 🔭 Focus: platform automation, supply-chain security, observability
- 🤝 Open to DevOps, Cloud and SRE roles, internships and freelance work

## Featured Projects

| Project | What it demonstrates | Stack |
|---|---|---|
| [**Train Ticket on AWS**](https://github.com/Passw0rd404/train-ticket-aws) | 40+ microservices on EKS with canaries gated on 5xx error rate and signed-image admission | EKS · Terraform · Argo CD · Rollouts · Karpenter · Kyverno · Cosign |
| [**Mastodon SRE**](https://github.com/Passw0rd404/mastodon-SRE) | HA self-hosted data layer, correlated logs, metrics and traces, read-only AI SRE assistant | Kubernetes · CloudNativePG · Valkey · LGTM · Falco |
| [**MERN on AWS**](https://github.com/Passw0rd404/mern-ecommerce-DevOps-version) | 3-tier architecture with private compute and in-place rolling deploys | CloudFront · NLB · ASG · CodeDeploy · Packer · Terraform |
| [**HiveBox**](https://github.com/Passw0rd404/HiveBox) | IoT temperature API built from scratch | FastAPI · kind · Valkey · Prometheus · Grafana |

## How I Ship

Delivery path from the Train Ticket platform:

```mermaid
flowchart LR
    A[Git push] --> B[GitHub Actions<br/>OIDC to AWS]
    B --> C[Trivy scan]
    C --> D[Cosign sign<br/>SBOM + provenance]
    D --> E[Argo CD sync]
    E --> F{Kyverno<br/>verifies signature}
    F --> G[Argo Rollouts canary]
    G --> H[EKS]
```

## Toolbox

| Area | Tools |
|---|---|
| **Cloud** | AWS (EKS, EC2, RDS, VPC, IAM, S3, CloudFront) · Cloudflare |
| **Containers** | Docker · Kubernetes · Helm · Kustomize · Karpenter |
| **IaC** | Terraform · Packer |
| **Delivery** | GitHub Actions · Argo CD · Argo Rollouts · CodeDeploy |
| **Observability** | Grafana · Loki · Tempo · Mimir · Alloy · Prometheus · OpenTelemetry |
| **Security** | Kyverno · Cosign · Trivy · Falco · External Secrets · Sealed Secrets |
| **Scripting** | Bash · Python |

---

<p align="center"><sub>Automate everything repeatable. Monitor everything important.</sub></p>
