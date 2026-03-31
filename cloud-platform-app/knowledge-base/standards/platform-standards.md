# Category: Platform Foundation

---

### PLT-01 — CAF Enterprise Scale Management Group Hierarchy
**Severity**: Critical
**Description**:
The Azure tenant must implement the CAF Enterprise Scale Management Group hierarchy before any production workloads are onboarded. The hierarchy must segregate platform services from application workloads and define clear governance boundaries.
**Guidance**:
- Deploy the following mandatory management group structure:
  ```
  Tenant Root Group
  ├── Platform
  │   ├── Management        ← Log Analytics, Automation, Azure Monitor
  │   ├── Identity          ← Domain Controllers, Entra Connect, PIM-only
  │   └── Connectivity      ← Hub VNet/vWAN, Firewall, DNS, ExpressRoute
  ├── Landing Zones
  │   ├── Corp              ← Internal/intranet-only workloads
  │   │   ├── Production
  │   │   └── Non-Production
  │   └── Online            ← Internet-facing/public workloads
  │       ├── Production
  │       └── Non-Production
  ├── Sandbox               ← Experimentation — zero production connectivity
  └── Decommissioned        ← Subscriptions pending retirement
  ```
- Deploy using the Azure Landing Zone IaC Accelerator with Azure Verified Modules (AVM) — do not build manually
- The legacy `terraform-azurerm-caf-enterprise-scale` module is archived August 2026 — use AVM-based deployment for all new and migration projects
- Azure Policy definitions and RBAC must be assigned at management group level, not subscription level
- All management group changes must be deployed via a reviewed CI/CD pipeline
**Evidence Requirements**:
- Azure portal Management Groups screenshot showing the full deployed hierarchy
- Confirmation that no subscriptions sit directly under the Tenant Root Group
- IaC source code or pipeline run confirming MG hierarchy deployed via AVM/Bicep/Terraform
- Policy assignment list showing assignments scoped to management groups (not individual subscriptions)
**Tags**: platform, management-groups, enterprise-scale, caf, hierarchy, avm

---

### PLT-02 — Platform Subscription Separation
**Severity**: Critical
**Description**:
Three dedicated platform subscriptions must exist to host shared infrastructure. Platform subscriptions must be owned exclusively by the central platform team and must not host application workloads.
**Guidance**:
- **Management subscription**: Hosts the central Log Analytics workspace, Azure Automation Account, Azure Monitor, Update Management, and the Microsoft Sentinel Security subscription (separate but adjacent)
- **Identity subscription**: Hosts Active Directory Domain Controllers (if required), Azure AD Connect servers, and any identity-related infrastructure. Must not host application workloads
- **Connectivity subscription**: Hosts the hub VNet (or Azure Virtual WAN), Azure Firewall, VPN/ExpressRoute Gateways, Azure Bastion, and all Private DNS Zones
- Apply subscription-level RBAC: platform team has `Owner`; application teams have `Reader` at most on platform subscriptions
- Apply Azure Policy at the Platform management group to restrict resource types and prevent application workload deployment in platform subscriptions
- Each platform subscription must have a budget and a dedicated Azure Policy assignment set appropriate to its function
**Evidence Requirements**:
- Subscription list screenshot showing three platform subscriptions under the Platform management group
- RBAC assignment screenshot for each platform subscription confirming no application team Owner/Contributor assignments
- Azure Policy assignment screenshot at Platform MG restricting resource types to approved platform resources
- Budget configuration screenshot for each platform subscription
**Tags**: platform, subscriptions, management-sub, identity-sub, connectivity-sub, separation

---

### PLT-03 — Subscription Vending Process
**Severity**: High
**Description**:
New application subscriptions must be provisioned through a formalised, automated subscription vending process. The vending process must apply all required governance, RBAC, networking, and monitoring configuration before handoff to the application team.
**Guidance**:
- Define a subscription vending request intake form capturing:
  - Workload name, description, and business owner
  - Environment type (production, non-production, sandbox)
  - Required connectivity (Corp or Online management group)
  - Data classification and applicable regulatory frameworks
  - Cost centre and budget allocation
- Automate subscription vending using one of:
  - Azure Landing Zone Subscription Vending module (AVM pattern)
  - Azure DevOps or GitHub Actions pipeline triggered by the request intake
- At provisioning, the vending pipeline must automatically:
  1. Create and place subscription in the correct management group
  2. Apply required Azure Policy assignments
  3. Configure required RBAC group assignments
  4. Enable Defender for Cloud plans
  5. Configure diagnostic settings to central Log Analytics workspace
  6. Set up budget and alert thresholds
  7. Peer the workload VNet to the hub (if connectivity required)
  8. Apply mandatory tags at subscription level
- Target: subscription ready for application team use within 1 business day of request approval
**Evidence Requirements**:
- Subscription vending request form or intake process screenshot
- CI/CD pipeline run screenshot showing automated subscription provisioning steps
- Sample of a recently vended subscription showing: correct MG placement, policies applied, budget configured, diagnostics active
- SLA report showing average time from request to delivery
**Tags**: platform, subscription-vending, automation, onboarding, landing-zone

---

### PLT-04 — Infrastructure as Code for All Platform Resources
**Severity**: Critical
**Description**:
All platform infrastructure must be managed as Infrastructure as Code (IaC). No platform resource may be created or modified manually via the Azure portal. IaC must be version-controlled, peer-reviewed, and deployed via CI/CD pipelines.
**Guidance**:
- Use Azure Verified Modules (AVM) as the building blocks for all new platform IaC
  - AVM modules are available for Bicep and Terraform: https://aka.ms/avm
  - AVM replaces the legacy ESLZ Terraform module (being archived August 2026)
- Store all IaC in a Git repository with:
  - Branch protection: minimum 2 reviewers required for merge to main
  - Required CI checks: IaC linting, security scanning (Checkov/tfsec/PSRule), and plan preview
  - Signed commits for platform repository maintainers
- Separate platform IaC repository from application workload repositories
- IaC file structure recommendation:
  ```
  /platform
    /management-groups
    /policies
    /rbac
    /connectivity
    /management
    /identity
  /modules (AVM references or custom modules)
  /pipelines
  ```
- Emergency break-fix changes must use PIM elevation, be documented, and raised as a ticket to "bring to code" within 5 business days
**Evidence Requirements**:
- Git repository screenshot showing platform IaC folder structure and branch protection rules
- CI/CD pipeline run showing IaC deployment stages (validate, plan, approve, deploy)
- AVM module usage confirmation (Bicep module declaration or Terraform `source = "Azure/..."`  reference)
- Azure Activity Log confirming no manual portal-based writes by human accounts in the last 30 days
**Tags**: platform, iac, azure-verified-modules, avm, bicep, terraform, gitops

---

### PLT-05 — Sandbox Environment Isolation
**Severity**: High
**Description**:
Sandbox subscriptions must be completely isolated from corporate networks, production landing zones, and the internet egress path. Sandbox must be a safe experimentation space with no risk of contaminating production data or infrastructure.
**Guidance**:
- Place all sandbox subscriptions under the Sandbox management group — never under Landing Zones
- Apply the following controls at the Sandbox management group via Azure Policy:
  - Deny VNet peering to any VNet in the Connectivity, Corp, or Online subscriptions
  - Deny ExpressRoute Gateway connections
  - Restrict resource deployment to non-production regions (or same regions as production — business decision)
  - Apply a maximum VM SKU restriction to prevent expensive accidental deployments
  - Set a maximum budget alert at a low threshold (e.g., £/$/€ 500/month per sandbox subscription)
- Sandbox subscriptions may have direct internet access (no forced tunnelling via hub Firewall) — this is intentional to allow experimentation without firewall rule changes
- Apply an automatic cleanup policy: sandbox subscriptions with no activity for 60 days must trigger owner notification; no activity for 90 days must result in subscription suspension
- Sandbox subscriptions must never hold production data, credentials, or connections to production systems
**Evidence Requirements**:
- Azure Policy assignment screenshot at Sandbox MG confirming peering and gateway deny policies
- Sandbox subscription budget configuration screenshot with low threshold alert
- Confirmation of no VNet peering between a sandbox VNet and any production or hub VNet
- Sandbox subscription auto-cleanup policy or Automation Runbook screenshot
**Tags**: platform, sandbox, isolation, experimentation, policy

---

### PLT-06 — IP Address Planning and IPAM
**Severity**: High
**Description**:
A centralised IP address management (IPAM) plan must be maintained and enforced to prevent address space conflicts between Azure landing zones, DR environments, and on-premises networks.
**Guidance**:
- Create and maintain a documented IP address allocation plan covering:
  - All production hub and spoke VNets
  - All non-production VNets
  - All sandbox VNets
  - On-premises network ranges (must not overlap with any Azure range)
  - DR VNets (must not overlap with production ranges)
  - Future growth allocation (plan 3–5 years ahead)
- Use large, non-overlapping address blocks (e.g., `10.0.0.0/8` split by environment and region):
  - Platform (hub): `10.0.0.0/16`
  - Production Corp LZs: `10.1.0.0/16` – `10.99.0.0/16`
  - Non-production LZs: `10.100.0.0/16` – `10.149.0.0/16`
  - Sandbox: `10.200.0.0/16` – `10.254.0.0/16`
- Use Azure VNet Manager or a third-party IPAM tool (e.g., NetBox) to track allocations and prevent conflicts
- Apply an automated check in the subscription vending pipeline to validate that newly requested VNet CIDR ranges do not conflict with existing allocations
**Evidence Requirements**:
- IP address allocation spreadsheet or IPAM tool screenshot showing all allocated ranges
- Confirmation that no VNet CIDR ranges overlap between production, non-production, and on-premises
- IPAM tool or VNet Manager screenshot if in use
- Subscription vending pipeline screenshot showing CIDR conflict validation step
**Tags**: platform, ipam, ip-addressing, vnet, cidr, conflict-prevention

---

### PLT-07 — Decommissioning Process for Retired Subscriptions
**Severity**: Medium
**Description**:
A controlled, documented process must exist for retiring Azure subscriptions to ensure data is preserved, audit trails are maintained, and costs are stopped in a controlled manner.
**Guidance**:
- Define the subscription decommissioning workflow:
  1. **Initiation**: Application owner submits decommission request to platform team
  2. **Pre-decommission checklist**: Confirm data retention requirements met, backup taken, dependencies identified and migrated, access revoked
  3. **Subscription transfer**: Move subscription to the Decommissioned management group — applies restrictive policies preventing new resource creation
  4. **Hold period**: 30–90 days in Decommissioned MG (configurable by workload criticality) — subscription is read-only
  5. **Log archive**: Export Activity Logs and diagnostic logs to long-term archive storage before deletion
  6. **Final deletion**: Delete subscription after hold period — record deletion date and approver
- Apply Azure Policy at the Decommissioned management group to deny all resource creation and deny VM start operations
- Retain decommissioned subscription audit logs for the period required by the most applicable regulatory framework
**Evidence Requirements**:
- Decommissioning workflow documentation with approver sign-off requirements
- Example of a recently decommissioned subscription showing MG movement to Decommissioned and eventual cancellation
- Azure Policy assignment at the Decommissioned MG showing deny-create and deny-start policies
- Log archive confirmation for a decommissioned subscription
**Tags**: platform, decommissioning, subscription-lifecycle, governance, data-retention
