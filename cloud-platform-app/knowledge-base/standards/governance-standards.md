# Category: Governance

---

### GOV-01 — Management Group Hierarchy
**Severity**: Critical
**Description**:
The Azure tenant must implement a Management Group hierarchy aligned to the CAF Enterprise Scale design. All subscriptions must be placed within the correct management group. No subscription may reside directly under the Tenant Root Group.
**Guidance**:
- Implement the following management group structure:
  ```
  Tenant Root Group
  ├── Platform
  │   ├── Management
  │   ├── Identity
  │   └── Connectivity
  ├── Landing Zones
  │   ├── Corp (internal workloads)
  │   │   ├── Production
  │   │   └── Non-Production
  │   └── Online (public-facing workloads)
  │       ├── Production
  │       └── Non-Production
  ├── Sandbox
  └── Decommissioned
  ```
- Azure Policy definitions and RBAC assignments must be placed at the highest appropriate management group level to maximise inheritance and minimise per-subscription configuration
- Platform subscriptions (Management, Identity, Connectivity) must be owned exclusively by the central platform team
- Workload subscriptions must sit under Landing Zones → Corp or Online, depending on internet exposure
- Sandbox subscriptions must have no network connectivity to Corp or production landing zones
**Evidence Requirements**:
- Azure portal Management Groups screenshot showing the full hierarchy
- Confirmation that no subscriptions sit directly under the Tenant Root Group
- Policy assignment list showing assignments at MG scope (not subscription scope)
- Confirmation of Sandbox subscription network isolation (no VNet peering to production)
**Tags**: governance, management-groups, hierarchy, enterprise-scale, caf

---

### GOV-02 — Mandatory Resource Tagging
**Severity**: Critical
**Description**:
All Azure resources deployed to production environments must carry a defined set of mandatory tags. Tags must be enforced via Azure Policy and must not rely on voluntary compliance.
**Guidance**:
- Define the following mandatory tags as the organisational baseline:

  | Tag Key | Description | Example Value |
  |---|---|---|
  | `Environment` | Deployment environment | `prod`, `preprod`, `uat`, `dev`, `test`, `sandbox` |
  | `CostCenter` | Financial cost centre code | `CC-1234` |
  | `WorkloadName` | Name of the workload or application | `hr-portal` |
  | `Owner` | Team or individual responsible | `platform-team@contoso.com` |
  | `DataClassification` | Sensitivity of data processed | `public`, `internal`, `confidential`, `restricted` |
  | `Criticality` | Business impact of the resource | `high`, `medium`, `low` |

- Enforce mandatory tags in production using Azure Policy `Deny` effect — deployments without required tags must fail
- Use Azure Policy `Modify` or `Append` effect to automatically apply default tag values (e.g., `Environment` derived from subscription name) where applicable
- Enable Azure Cost Management tag inheritance to propagate subscription-level tags to resource-level cost reports
- Enforce tagging via CI/CD pipeline linting (validate tag presence before deployment)
**Evidence Requirements**:
- Azure Policy assignment screenshot showing mandatory tag enforcement (Deny mode) in production MGs
- Tag compliance report from Azure Policy showing percentage of compliant resources (target: > 95% in production)
- Resource Group or Resource screenshot showing all mandatory tags applied
- Azure Cost Management tag inheritance configuration screenshot
**Tags**: governance, tagging, cost-allocation, policy, resource-management

---

### GOV-03 — Azure Policy — Guardrail Enforcement
**Severity**: Critical
**Description**:
Critical platform guardrails must be enforced using Azure Policy `Deny` and `DeployIfNotExists` (DINE) effects. Audit-only policies are insufficient for security and compliance-critical controls. Policy definitions must be managed as code.
**Guidance**:
- Classify policies into enforcement tiers:
  - **Deny**: Prevents non-compliant resource creation (e.g., block public network access on Key Vault, deny VMs with public IPs in Corp, block unencrypted storage)
  - **DeployIfNotExists (DINE)**: Automatically remediates non-compliant resources (e.g., deploy diagnostic settings, enable Defender plans, install monitoring agents)
  - **Audit**: Used only for informational visibility where Deny would break existing workloads — must have a remediation plan
  - **Append/Modify**: Used for tag enforcement and configuration defaults
- Assign the following critical Deny policies at the Landing Zones management group:
  - Deny public network access on Key Vault
  - Deny public network access on Storage Accounts (Corp LZ)
  - Deny public IP assignment to VMs (Corp LZ)
  - Deny unencrypted VM disks
  - Deny resource deployment outside approved regions
  - Deny VM creation without Azure Monitor agent
- Manage all Azure Policy definitions, initiatives, and assignments as code in source control (Policy-as-Code)
- Review policy compliance weekly; critical violations must trigger an immediate alert
**Evidence Requirements**:
- Azure Policy compliance dashboard showing policy effects per initiative (Deny, DINE, Audit split)
- Evidence that critical policies use Deny or DINE (not Audit-only) in production
- Source control repository screenshot showing Policy-as-Code (JSON/Bicep/Terraform) files
- Azure Policy compliance alert rule screenshot
**Tags**: governance, azure-policy, deny, dine, guardrails, policy-as-code

---

### GOV-04 — Resource Deployment Region Restriction
**Severity**: High
**Description**:
Azure resources must only be deployed to approved Azure regions that meet the organisation's data residency, latency, and regulatory requirements. Deployments to non-approved regions must be blocked via Azure Policy.
**Guidance**:
- Define a list of approved Azure regions aligned to:
  - Data residency requirements (e.g., EU data must stay within EU regions for GDPR)
  - Latency and performance requirements for end users
  - Regulatory requirements (e.g., Government Cloud requirements, financial services regional mandates)
- Assign an `Allowed locations` Azure Policy (Deny effect) at the root management group for resource groups and resources
- Assign a separate `Allowed locations for resource groups` policy — both must be assigned
- Define a formal exception process for temporary or one-off deployments outside approved regions (requires security and compliance sign-off)
- Review and update the approved region list annually as Azure region availability and data residency laws evolve
**Evidence Requirements**:
- Azure Policy assignment screenshot showing region restriction policy at root or Landing Zones MG level
- Policy compliance report showing deployments blocked or flagged outside approved regions
- Approved region list document with justification and sign-off date
- Exception log for any approved deployments outside the approved region list
**Tags**: governance, region-restriction, data-residency, policy, compliance

---

### GOV-05 — Resource Locks on Platform Infrastructure
**Severity**: High
**Description**:
All critical production platform infrastructure must be protected by Azure Resource Locks to prevent accidental deletion or modification. Lock removal must require elevated privileged access via PIM.
**Guidance**:
- Apply `CanNotDelete` locks on the following platform resources as a minimum:
  - Hub VNet and all subnets
  - ExpressRoute circuit and VPN Gateway
  - Azure Firewall and Firewall Policy
  - Azure Bastion
  - Central Log Analytics Workspace (Management subscription)
  - Recovery Services Vaults (Backup)
  - Private DNS Zones (Connectivity subscription)
  - Key Vaults storing platform secrets or CMK keys
- Apply `ReadOnly` locks on network topology resources (route tables, NSGs) in the Connectivity subscription to prevent accidental rule changes outside the platform change process
- Lock removal must be gated behind PIM elevation to the `Owner` or `Lock Administrator` role — removing locks should be logged and alert the platform team
- Deploy resource locks via IaC (Bicep/Terraform) as part of the platform landing zone template — not manually applied
**Evidence Requirements**:
- Azure portal resource lock screenshot for each critical platform resource category listed above
- Evidence that locks are deployed via IaC (Bicep/Terraform code snippet or pipeline run)
- Azure Activity Log screenshot showing a lock removal event (if any) with associated PIM activation record
**Tags**: governance, resource-locks, platform-protection, iam, cannotdelete

---

### GOV-06 — Cloud Centre of Excellence (CCoE) and RACI
**Severity**: High
**Description**:
A formal Cloud Centre of Excellence (CCoE) or equivalent platform governance team must be established with defined responsibilities, a published RACI model, and operating procedures for all platform change processes.
**Guidance**:
- Define and publish a RACI matrix covering at minimum:
  - Management group and subscription management
  - Azure Policy authoring and assignment
  - Platform IaC development and deployment
  - Networking changes (hub, firewall rules, peering)
  - Identity and access management
  - Security tooling (Defender, Sentinel)
  - Cost management and FinOps reviews
  - Workload onboarding (subscription vending)
- Publish the RACI to all platform and application teams — available in an accessible internal wiki or SharePoint
- Define an operating model: how workload teams request platform changes, how long SLAs are, and escalation paths
- Align CCoE responsibilities to the Azure Shared Responsibility Model — clearly distinguish Microsoft-managed vs. customer-managed responsibilities
- Review and update the RACI at minimum annually or after significant organisational changes
**Evidence Requirements**:
- Published RACI document with version date and sign-off
- CCoE team membership list with roles
- Operating model document covering: change request process, SLAs, and escalation procedures
- Evidence of the RACI being communicated to stakeholders (e.g., email, team wiki link)
**Tags**: governance, ccoe, raci, operating-model, shared-responsibility

---

### GOV-07 — Governance Visibility and Reporting
**Severity**: Medium
**Description**:
A governance visibility tool must be deployed to continuously inventory and report on policy assignments, RBAC assignments, compliance state, and management group topology across the entire Azure estate.
**Guidance**:
- Deploy Azure Governance Visualizer (AzGovViz) or equivalent tooling to produce continuous governance reports
- AzGovViz outputs: MG hierarchy, policy assignments per scope, RBAC assignments, Blueprints, and resource inventory
- Schedule automated AzGovViz runs (minimum weekly) and publish reports to an internal portal or storage account
- Use the AzGovViz policy version checker to ensure ALZ policy assignments are up to date with the latest CAF releases
- Alternatively or in addition, build Azure Monitor Workbooks for governance metrics: policy compliance %, RBAC assignment count per scope, and tagging compliance
- Include governance metrics in monthly platform operations reporting to leadership
**Evidence Requirements**:
- AzGovViz report (HTML output) or equivalent governance dashboard screenshot
- Evidence of automated scheduled runs (Azure DevOps pipeline or GitHub Actions schedule)
- Governance report shared with security and leadership stakeholders in the last 30 days
**Tags**: governance, azgovviz, visibility, reporting, policy-inventory

---

### GOV-08 — Governance Minimum Viable Product (MVP) Before Workload Onboarding
**Severity**: Critical
**Description**:
Before any workload subscription is onboarded to production, a governance MVP must be in place. The governance MVP must cover all five CAF governance disciplines at a baseline level.
**Guidance**:
- The governance MVP must cover:
  1. **Cost Management**: Budget alerts configured on all subscriptions; mandatory cost tags enforced
  2. **Security Baseline**: MCSB initiative assigned; Defender for Cloud enabled; Secure Score target defined
  3. **Resource Consistency**: Naming convention defined; resource group structure documented; required tags enforced
  4. **Identity Baseline**: PIM configured; RBAC group assignments defined; managed identities standard
  5. **Deployment Acceleration**: IaC templates approved; subscription vending process documented; CI/CD pipelines for platform changes
- The governance MVP must be reviewed and signed off by the CCoE before the first production workload is onboarded
- Document deviations from the MVP with a time-bound remediation plan and risk owner
**Evidence Requirements**:
- Governance MVP checklist with completion status for all five disciplines
- Sign-off record from CCoE lead or CISO equivalent before first production workload onboarding
- Deviation log with risk acceptance, risk owner, and remediation target date
**Tags**: governance, mvp, onboarding, five-disciplines, pre-requisite
