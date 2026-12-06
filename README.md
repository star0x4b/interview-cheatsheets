# DevOps Interview Cheatsheets

These sheets help you prepare for a Senior DevOps interview. The main focus is AWS, GCP, Kubernetes, Terraform, observability and cost. Each sheet uses simple English (see [STYLE-GUIDE.md](STYLE-GUIDE.md)). Each sheet ends with interview questions and a glossary. [CHANGES.md](CHANGES.md) lists the facts that were corrected and the facts that are not verified.

## Vacancy requirement → sheet

| Requirement in the vacancy | Read this |
|---|---|
| AWS: EC2, RDS, SQS, S3, OpenSearch, VPC, IAM | [aws-core-services-cheatsheet.md](aws-core-services-cheatsheet.md) |
| AWS: EKS | [aws-eks-devops-cheatsheet.md](aws-eks-devops-cheatsheet.md) (broad), then [eks-aws-interview-cheatsheet.md](eks-aws-interview-cheatsheet.md) (deep dive) |
| Kubernetes administration and troubleshooting | [kubernetes-interview-cheatsheet.md](kubernetes-interview-cheatsheet.md) |
| GCP, BigQuery, Compute Engine, data pipelines | [gcp-bigquery-cheatsheet.md](gcp-bigquery-cheatsheet.md) |
| Terraform: modules, state, multi-provider | [terraform-cheatsheet.md](terraform-cheatsheet.md) |
| Observability, alerting, incident response, L2 on-call | [observability-alerting-incident-response-cheatsheet.md](observability-alerting-incident-response-cheatsheet.md) |
| Linux, networking, security fundamentals | [linux-networking-security-cheatsheet.md](linux-networking-security-cheatsheet.md) |
| Cloudflare (R2, caching, edge) and Hetzner | [cloudflare-hetzner-cheatsheet.md](cloudflare-hetzner-cheatsheet.md) |
| FinOps and cloud cost optimization | [finops-cost-optimization-cheatsheet.md](finops-cost-optimization-cheatsheet.md) |
| AI/ML workload infrastructure | [ai-ml-infrastructure-cheatsheet.md](ai-ml-infrastructure-cheatsheet.md) |
| CI/CD, release reliability, developer experience | [gitlab-ci-interview-cheatsheet.md](gitlab-ci-interview-cheatsheet.md), [jenkins-interview-cheatsheet.md](jenkins-interview-cheatsheet.md) |
| Trade-offs, ownership, mentoring, English communication | [senior-devops-behavioral-cheatsheet.md](senior-devops-behavioral-cheatsheet.md) |
| OpenSearch / ELK performance | [aws-core-services-cheatsheet.md](aws-core-services-cheatsheet.md) (OpenSearch section), [observability-alerting-incident-response-cheatsheet.md](observability-alerting-incident-response-cheatsheet.md) (logs section) |

## Other sheets (useful, but not in this vacancy)

| Sheet | Topic |
|---|---|
| [kafka-interview-cheatsheet.md](kafka-interview-cheatsheet.md) | Kafka for interviews (short). Read this first. |
| [kafka-devops-manual.md](kafka-devops-manual.md) | Kafka operations manual (long, detailed). |
| [service-mesh-istio-cheatsheet.md](service-mesh-istio-cheatsheet.md) | Service mesh and Istio. |
| [platform_engineer_interview_prep.md](platform_engineer_interview_prep.md) | Platform engineering, multi-cluster, workflow orchestration. Made for an earlier SAP vacancy. |

## Suggested study order

1. Terraform, AWS core services, Kubernetes. These are the hard requirements.
2. EKS sheets.
3. Observability and incident response. Linux, networking and security.
4. GCP and BigQuery.
5. FinOps, Cloudflare and Hetzner, AI/ML infrastructure.
6. Behavioral sheet. Prepare your own stories the day before the interview.
