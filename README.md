# Hey, I'm Frank Olugo

**DevOps / Site Reliability Engineer** based in Houston, TX.

I build resilient, observable, and secure cloud infrastructure across Kubernetes and the major cloud platforms. My work focuses on platform engineering, incident readiness, DevSecOps automation, and disaster recovery.

## What I Work With

**Cloud & Infrastructure**  
`AWS` `Azure` `GCP` `Terraform` `Pulumi` `CloudFormation`

**Containers & Orchestration**  
`Kubernetes` `EKS` `Docker` `Helm` `Istio` `Argo CD`

**CI/CD & Security**  
`GitHub Actions` `GitLab CI` `Jenkins` `Trivy` `Semgrep` `HashiCorp Vault`

**Observability & SRE**  
`Prometheus` `Grafana` `ELK Stack` `OpenTelemetry` `Datadog` `PagerDuty`

**Languages & Scripting**  
`Python` `Bash` `Go` `HCL` `YAML`

## Projects

**[platform-control-plane](https://github.com/bukx/platform-control-plane)** — Go  
An internal developer platform control plane: namespace and resource provisioning requests move through a lifecycle of approval, reconciliation, and audit. Implements OIDC/JWT auth with JWKS rotation, HMAC-signed approvals, a Postgres-backed work queue with lease renewal, and a GitOps reconciler that renders and commits Kubernetes manifests. Ships a Helm chart and OpenTelemetry instrumentation.

**[kubeguard](https://github.com/bukx/kubeguard)** — Go  
A Kubernetes operator enforcing platform guardrails: namespace lifecycle automation with TTL-based reclamation, a validating admission webhook for pod security constraints, and SLO definitions compiled into Prometheus alerting rules. Built on controller-runtime.

**[event-driven-data-pipeline](https://github.com/bukx/event-driven-data-pipeline)** — Python, Terraform  
Streaming ingestion on Amazon MSK with instrumented producers and consumers, Kubernetes-based consumer deployments, and Airflow orchestration for batch loads into Snowflake.

**[observability-platform](https://github.com/bukx/observability-platform)** — Python, Docker  
A runnable local observability stack — Prometheus, Grafana, OpenTelemetry Collector, Jaeger, and Elasticsearch — with SLI/SLO dashboards, alerting rules, and a demo service emitting real metrics and traces. Intended for learning and experimentation, not production deployment.

**[terraform-aws-eks-platform](https://github.com/bukx/terraform-aws-eks-platform)** — Terraform  
An opinionated EKS baseline: cluster and node provisioning, Karpenter autoscaling, Argo CD, kube-prometheus-stack, Istio ingress, cert-manager, ExternalDNS, plus CloudTrail, VPC Flow Logs, and AWS Config for audit logging.

**[multicloud-disaster-recovery](https://github.com/bukx/multicloud-disaster-recovery)** — Terraform, Pulumi, Python  
Cross-cloud failover architecture spanning AWS, Azure, and GCP, with Route 53 health-check-driven DNS failover and scripted database promotion.

**[gitops-ecommerce-eks](https://github.com/bukx/gitops-ecommerce-eks)** — Terraform, Kubernetes  
EKS platform provisioned with Terraform and delivered via GitOps — Argo CD, Helm, and Istio — for a containerized catalog service.

## Focus Areas

- Platform engineering for Kubernetes-based systems
- Reliability, observability, and incident response
- Secure CI/CD and cloud infrastructure automation
- Multi-region and multi-cloud resilience patterns

## Connect

- Based in Houston, TX
- Open to DevOps / SRE opportunities
