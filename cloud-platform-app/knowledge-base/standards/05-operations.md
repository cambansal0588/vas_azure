# Category: Operations

## OPS-01 — Monitoring and Alerting
**Severity**: High
**Description**: All production workloads must have monitoring and alerting configured in Azure Monitor with defined response procedures.
**Guidance**:
- Deploy Log Analytics Workspace(s) with centralised log collection
- Configure diagnostic settings on all resources to send logs to Log Analytics
- Set up Azure Monitor alerts for critical metrics (CPU, memory, availability, error rates)
- Define alert severity levels and response SLAs (P1: 15min, P2: 1hr, P3: 4hr)
**Evidence**:
- Log Analytics Workspace configuration and data sources
- Alert rules configuration per workload
- On-call runbook with response SLAs
**Tags**: operations,monitoring,alerting,log-analytics

## OPS-02 — Backup and Recovery
**Severity**: Critical
**Description**: All production data must have backup configured and tested. Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO) must be defined and met.
**Guidance**:
- Enable Azure Backup for all VMs, databases, and file shares
- Define and document RTO/RPO for each workload
- Test backup restoration at least quarterly
- Store backup data in a separate region (geo-redundant)
- Enable soft delete on all backup vaults
**Evidence**:
- Azure Backup policy configuration per workload
- Documented RTO/RPO per workload
- Quarterly backup restoration test results
- Geo-redundant backup confirmation
**Tags**: operations,backup,recovery,rto,rpo

## OPS-03 — Patch Management
**Severity**: High
**Description**: All virtual machines must be enrolled in Azure Update Manager with automated patching enabled. Critical patches must be applied within 30 days.
**Guidance**:
- Enroll all VMs in Azure Update Manager
- Configure automatic patching during maintenance windows
- Critical patches: apply within 30 days; Security patches: within 60 days
- Patch non-production environments first, then production
- Maintain a patch compliance report
**Evidence**:
- Azure Update Manager compliance report
- Maintenance window configuration
- Patch application history for last 90 days
**Tags**: operations,patching,update-manager

## OPS-04 — Availability and Redundancy
**Severity**: High
**Description**: Production workloads must be deployed across Availability Zones or regions to meet availability SLAs.
**Guidance**:
- Deploy stateless tiers (App Service, AKS) with zone redundancy enabled
- Use zone-redundant storage (ZRS) or geo-redundant storage (GRS) for data
- Configure auto-scaling based on load metrics
- Test failover procedures annually
**Evidence**:
- Architecture diagram showing zone/region redundancy
- Auto-scale configuration screenshot
- SLA documentation for each workload tier
- Annual failover test results
**Tags**: operations,availability,zones,redundancy

## OPS-05 — Infrastructure as Code
**Severity**: Medium
**Description**: All Azure infrastructure must be defined and deployed via Infrastructure as Code. Manual portal deployments to production are prohibited.
**Guidance**:
- Use Bicep or Terraform for all Azure infrastructure
- Store IaC in version-controlled repositories
- Use CI/CD pipelines (Azure DevOps or GitHub Actions) for deployments
- Validate templates with linting and policy checks before deployment
**Evidence**:
- IaC repository link and structure screenshot
- CI/CD pipeline configuration
- Evidence that production resources match IaC definitions (drift detection)
**Tags**: operations,iac,bicep,terraform,devops
