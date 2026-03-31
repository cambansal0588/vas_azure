# Category: Operational Excellence

---

### OPS-01 — Centralised Logging and Diagnostics
**Severity**: Critical
**Description**:
All Azure resources must be configured to send diagnostic logs and metrics to the centralised Log Analytics workspace in the Management subscription. Automatic configuration must be enforced via Azure Policy to cover all existing and future resources.
**Guidance**:
- Deploy a single centralised Log Analytics workspace in the Management subscription
- Apply an Azure Policy `DeployIfNotExists` (DINE) initiative to automatically configure diagnostic settings on all resource types to send logs to the central workspace
- Ensure the following log categories are captured for platform resources:
  - Azure Firewall: AzureFirewallApplicationRule, AzureFirewallNetworkRule, AzureFirewallDnsProxy
  - Key Vault: AuditEvent, AzurePolicyEvaluationDetails
  - Activity Logs: All subscriptions streamed to central workspace
  - Entra ID: Sign-in logs, audit logs, identity protection events
  - Network Security Groups: (use VNet Flow Logs — not NSG Flow Logs)
  - Azure Kubernetes Service: kube-apiserver, kube-audit, kube-controller-manager, guard
- Set Log Analytics workspace retention: 90 days hot, up to 7 years archive using the Auxiliary or Archive tier
- Apply workspace RBAC: operations team — `Log Analytics Contributor`; application teams — `Log Analytics Reader` scoped to their workspace table
**Evidence Requirements**:
- Azure Policy compliance report showing DINE diagnostic settings policy coverage (target: > 98% of resources)
- Log Analytics workspace screenshot confirming all required log sources are ingesting and current
- Log Analytics workspace retention settings screenshot
- Resource count of "unconfigured" resources (target: zero in production)
**Tags**: operations, logging, log-analytics, diagnostics, monitoring, dine

---

### OPS-02 — Operations Baseline Definition
**Severity**: Critical
**Description**:
A documented operations baseline must define minimum operational standards for every workload tier. The baseline must cover monitoring SLAs, backup requirements, patch management cadence, and update management.
**Guidance**:
- Define workload tiers and corresponding operational requirements:

  | Tier | Description | Alert Response SLA | Backup Frequency | Patch Cadence |
  |---|---|---|---|---|
  | Tier 1 | Mission-critical (production) | P1: < 15 min | Daily + geo-redundant | Monthly + emergency |
  | Tier 2 | Business-important (production) | P1: < 1 hr | Daily | Monthly |
  | Tier 3 | Standard (non-production) | P2: < 4 hr | Weekly | Quarterly |
  | Tier 4 | Low impact (dev/sandbox) | P3: < 1 day | Optional | Best effort |

- Publish the operations baseline to all application and platform teams
- Enforce patch management via Azure Update Manager — configure automatic assessment and patching schedules aligned to tier
- Review the operations baseline annually or after major architectural changes
**Evidence Requirements**:
- Published operations baseline document (current version with approval date)
- Azure Update Manager patch schedule screenshot showing schedules per workload tier
- On-call rota or escalation path documented and accessible to all relevant teams
**Tags**: operations, baseline, sla, patch-management, update-manager, workload-tiers

---

### OPS-03 — Azure Monitor Baseline Alerts (AMBA)
**Severity**: High
**Description**:
The Azure Monitor Baseline Alerts (AMBA) initiative must be deployed for all platform landing zone resources to provide out-of-the-box alerting aligned to CAF guidance. All P1 and P2 alerts must be routed to an actionable ITSM endpoint.
**Guidance**:
- Deploy the AMBA policy initiative via the ALZ-Monitor GitHub repository or equivalent IaC deployment
- AMBA covers baseline alerts for: VPN Gateway, ExpressRoute Circuit, Azure Firewall, Log Analytics Workspace, Key Vault, Recovery Services Vault, Azure Front Door, and more
- Configure Alert Processing Rules to route:
  - P1 (Critical) alerts → PagerDuty / OpsGenie / ServiceNow Incident (immediate)
  - P2 (High) alerts → Team email + ITSM ticket creation
  - P3 (Medium) alerts → ITSM ticket creation only
  - P4 (Informational) → Log only; no ticket
- Define suppression windows for planned maintenance
- Review all active alert rules quarterly; retire alerts with no action history (alert noise reduction)
- Integrate Azure Monitor alerts with Microsoft Teams using Action Groups for real-time operational notifications
**Evidence Requirements**:
- AMBA policy initiative assignment screenshot confirming deployment across Platform MG
- Azure Monitor alert rules list screenshot confirming AMBA rules are active
- Action Group configuration screenshot showing ITSM integration (PagerDuty, ServiceNow, or equivalent)
- Evidence of at least one alert firing and being actioned in the last 30 days (demonstrates end-to-end routing)
**Tags**: operations, amba, azure-monitor, alerting, itsm, action-groups

---

### OPS-04 — Business Continuity and Disaster Recovery (BCDR)
**Severity**: Critical
**Description**:
Every production workload must have a documented BCDR plan with defined Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO). Failover procedures must be tested annually. BCDR must be tiered by business criticality.
**Guidance**:
- Define BCDR tiers aligned to business impact:
  - **Tier 1** (Mission-critical): RPO ≤ 1 hour, RTO ≤ 4 hours — Active-passive or active-active multi-region
  - **Tier 2** (Business-important): RPO ≤ 4 hours, RTO ≤ 24 hours — Azure Site Recovery + geo-redundant backup
  - **Tier 3** (Standard): RPO ≤ 24 hours, RTO ≤ 72 hours — Azure Backup with GRS, no cross-region replication
- For VM-based workloads: Enable Azure Site Recovery (ASR) for Tier 1 and Tier 2
- For PaaS: Leverage native geo-replication (Azure SQL geo-replication, Cosmos DB multi-region writes, Storage GRS)
- Deploy centralised backup governance using Azure Backup Center; apply backup policies via Azure Policy (`DeployIfNotExists`)
- Enable immutable backup vaults for production workloads to prevent ransomware-related backup deletion
- Do not use overlapping IP address ranges between production and DR networks
- Conduct and document annual failover drills for all Tier 1 workloads; document results and improvement actions
**Evidence Requirements**:
- BCDR register listing all production workloads with tier, RPO, RTO, and DR approach
- Azure Site Recovery replication health screenshot for all Tier 1 workloads
- Azure Backup Center dashboard showing policy compliance across all subscriptions
- Immutable vault configuration screenshot for production Recovery Services Vaults
- Last annual failover drill report (date, workloads tested, RTO achieved, findings)
**Tags**: operations, bcdr, rpo, rto, azure-site-recovery, azure-backup, failover

---

### OPS-05 — Resource Naming Convention
**Severity**: High
**Description**:
A CAF-aligned naming convention must be defined, documented, and enforced for all Azure resources. Resource names must encode resource type, workload, environment, region, and instance number. Naming must be automated via IaC to prevent inconsistency.
**Guidance**:
- Adopt the CAF naming pattern: `{resource-type-abbreviation}-{workload}-{environment}-{region}-{instance}`
  - Example VM: `vm-hrportal-prod-eus-001`
  - Example Key Vault: `kv-hrportal-prod-eus-001`
  - Example Storage Account (no hyphens): `sthrportalprodeus001`
- Use official CAF resource type abbreviations published at: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations
- Use standardised environment codes: `prod`, `preprod`, `uat`, `dev`, `test`, `sandbox`
- Use standardised region codes: `eus` (East US), `weu` (West Europe), `sea` (Southeast Asia), etc.
- Automate name generation using the Azure CAF Naming Terraform provider (`aztfmod/azurecaf`) or the Bicep naming module
- Enforce naming validation in CI/CD pipeline using linting rules — pipeline must fail on non-compliant names
- Resource group naming pattern: `rg-{workload}-{environment}-{region}`
**Evidence Requirements**:
- Published naming convention document with examples per resource type
- IaC code snippet or pipeline screenshot showing automated name generation (azurecaf module or equivalent)
- CI/CD pipeline screenshot showing naming lint step with pass/fail gate
- Sample of recently deployed resources demonstrating consistent naming compliance
**Tags**: operations, naming-convention, caf, iac, resource-organisation

---

### OPS-06 — Platform CI/CD Pipeline and GitOps
**Severity**: Critical
**Description**:
All platform changes — including Azure Policy updates, networking changes, RBAC modifications, and management group restructuring — must be deployed exclusively via reviewed, approved CI/CD pipelines. No manual portal changes to the platform are permitted.
**Guidance**:
- Maintain all platform infrastructure in source control (Git) with branch protection rules: PR required, minimum 2 reviewers, passing CI checks required before merge
- Separate pipelines for:
  1. Platform landing zone changes (Policy, MG, RBAC, networking)
  2. Per-application workload deployments
- Pipeline stages must include: Validate → Plan/Preview → Approval Gate → Deploy → Post-Deploy Verification
- Use OIDC Workload Identity Federation for pipeline authentication to Azure — never store service principal client secrets in pipeline variables or Key Vault for pipeline use
- For emergency manual changes: use PIM to elevate, document the change, and raise a follow-up ticket to "bring to code" within 5 business days
- Enable pipeline audit logs — retain pipeline run history for minimum 12 months
**Evidence Requirements**:
- Source control repository screenshot showing platform IaC with branch protection rules configured
- CI/CD pipeline run screenshot showing all stages (validate, plan, approve, deploy, verify)
- Service connection or Workload Identity Federation configuration screenshot (OIDC, not client secret)
- Evidence that no recent production platform changes were made via portal (Azure Activity Log showing no manual writes from non-service-principal identities)
**Tags**: operations, cicd, gitops, iac, platform-automation, oidc, devops

---

### OPS-07 — Shift-Left Security in CI/CD
**Severity**: High
**Description**:
Security scanning must be embedded at every stage of the CI/CD pipeline. Infrastructure as Code must be scanned for misconfigurations before deployment. Secret scanning must prevent credentials from being committed to source control.
**Guidance**:
- Implement the following security gates in all CI/CD pipelines:
  - **IaC static analysis**: Run Checkov, tfsec, or PSRule for Azure — fail pipeline on Critical/High severity findings
  - **Secret scanning**: Enable GitHub Advanced Security or Azure DevOps secret scanning — block commits containing credentials, connection strings, or API keys
  - **Dependency scanning**: Scan dependencies for known CVEs (OWASP Dependency-Check, Dependabot, or equivalent)
  - **Container image scanning**: If containers are used, scan images with Microsoft Defender for Containers or Trivy before push to ACR
  - **Compliance pre-flight**: Run `az policy state` or ARM-TTK to validate templates against assigned policies before deployment
- All Critical findings must be blocking (pipeline fails); High findings must trigger a mandatory review within 24 hours
- Maintain a pipeline security findings log and track trend of findings per sprint
**Evidence Requirements**:
- CI/CD pipeline YAML screenshot showing security scanning steps with pass/fail gates
- Sample Checkov or tfsec scan output showing findings and blocked pipeline run
- Secret scanning configuration screenshot (GitHub Advanced Security or Azure DevOps equivalent)
- Trend report showing number of security findings per sprint over last 3 months (target: decreasing trend)
**Tags**: operations, devsecops, shift-left, checkov, tfsec, secret-scanning, ci-cd

---

### OPS-08 — Azure Advisor and Well-Architected Framework Reviews
**Severity**: Medium
**Description**:
Azure Advisor recommendations must be reviewed and actioned on a regular cadence. All Tier 1 production workloads must undergo a Microsoft Well-Architected Framework (WAF) review at minimum annually.
**Guidance**:
- Review Azure Advisor recommendations weekly across all five pillars: High Availability, Security, Performance, Cost, and Operational Excellence
- Assign an Advisor owner per subscription — responsible for actioning or accepting/suppressing recommendations with justification
- High-severity Advisor recommendations must be actioned within 30 days; Medium within 90 days
- Configure Azure Advisor alerts to notify subscription owners when new High-severity recommendations are generated
- Conduct a Microsoft WAF review annually for all Tier 1 workloads using the Azure Well-Architected Review tool (https://learn.microsoft.com/en-us/assessments/)
- Produce a WAF review report with findings, recommendations, and a prioritised remediation backlog
- Track WAF review score improvement over consecutive annual reviews
**Evidence Requirements**:
- Azure Advisor dashboard screenshot showing recommendation status across all subscriptions
- Evidence of recent Advisor recommendation actioned (closed recommendation with resolution note)
- WAF review report from the last 12 months for at least one Tier 1 workload
- WAF review remediation backlog screenshot or tracking document
**Tags**: operations, azure-advisor, waf, well-architected-review, continuous-improvement
