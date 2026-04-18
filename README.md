# idp-platform

> Internal Developer Platform on AWS/EKS — push code, get a running environment with observability, secrets, and policy enforcement. No tickets.

![status](https://img.shields.io/badge/status-work--in--progress-orange)
![iac](https://img.shields.io/badge/IaC-Terraform-623CE4)
![gitops](https://img.shields.io/badge/GitOps-ArgoCD-EF7B4D)
![secrets](https://img.shields.io/badge/Secrets-Vault-000000)
![policy](https://img.shields.io/badge/Policy-Kyverno-1E88E5)
![observability](https://img.shields.io/badge/Observability-Prometheus%20%7C%20Grafana%20%7C%20Loki-E6522C)

---

## What is this

A reference IDP that collapses the "new environment" flow to a single `git push`. In my previous role this took three days of manual work — here it takes under 8 minutes.

## Target architecture

```mermaid
flowchart LR
  Dev([Developer]) -->|git push| Repo[(Service repo)]
  Repo -->|CI| GHA[GitHub Actions]
  GHA -->|image| ECR[(ECR)]
  GHA -->|manifests| Apps[(apps/)]
  Apps -->|sync| Argo[ArgoCD]
  Argo --> EKS[(EKS)]
  Vault[(Vault)] -->|ESO| EKS
  Kyverno((Kyverno)) -->|admission| EKS
  EKS --> Prom[(Prometheus)]
  EKS --> Loki[(Loki)]
  Prom --> Graf[Grafana]
  Loki --> Graf
```

## Stack

| Layer         | Tool                                        |
| ------------- | ------------------------------------------- |
| Infra         | Terraform                                   |
| GitOps        | ArgoCD (App-of-Apps)                        |
| Secrets       | HashiCorp Vault + External Secrets Operator |
| Policy        | Kyverno                                     |
| Observability | Prometheus, Grafana, Loki, Alertmanager     |
| Self-service  | cookiecutter (Backstage stretch goal)       |
| Supply chain  | Trivy                                       |

## Repo layout

```
idp-platform/
├── bootstrap/          # S3 + DynamoDB for TF state
├── infra/
│   ├── modules/        # VPC, EKS, IAM, ECR
│   └── envs/
├── apps/               # ArgoCD Applications
├── platform/           # Add-ons (vault, kyverno, observability…)
├── templates/          # cookiecutter service template
├── docs/
│   ├── adr/
│   ├── runbooks/
│   └── postmortems/
└── .github/workflows/
```

## Roadmap

See the full checklist in [docs/roadmap.md](docs/roadmap.md) (coming soon).

## License

[MIT](LICENSE)
