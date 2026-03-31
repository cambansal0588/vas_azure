# Category: Cost Management

---

### COST-01 — Subscription Budget Alerts
**Severity**: Critical
**Description**:
Every Azure subscription must have at least one Azure Cost Management budget configured with alert thresholds. No subscription may operate in production without a budget. Alerts must reach both technical and financial stakeholders.
**Guidance**:
- Create budgets in Azure Cost Management for every subscription — monthly budget aligned to forecasted spend
- Configure multi-level budget alert thresholds:
  - 50% of budget: Notify subscription technical owner (informational)
  - 80% of budget: Notify technical owner + FinOps team (warning)
  - 100% of budget: Notify technical owner + FinOps team + business unit finance owner (critical)
  - 110% of budget (forecast alert): Trigger immediate review before month-end overage
- Set budget scope at both subscription level and resource group level for high-spend workloads
- Review and update budget amounts quarterly — account for growth, new workloads, and reservation expirations
- Do not rely solely on budget alerts — combine with anomaly detection (COST-07)
**Evidence Requirements**:
- Azure Cost Management budget screenshot for a sample of subscriptions showing configured amounts and thresholds
- Budget alert email or notification screenshot confirming end-to-end delivery
- Budget coverage report showing 100% of production subscriptions have budgets configured
- Evidence of quarterly budget review (e.g., calendar invite, FinOps review notes)
**Tags**: cost, budget, alerts, finops, cost-management

---

### COST-02 — Cost Allocation Tag Enforcement
**Severity**: Critical
**Description**:
All production Azure resources must carry cost allocation tags to enable chargeback and showback reporting by business unit, workload, and cost centre. Tag compliance must be enforced via Azure Policy with no untagged resources in production.
**Guidance**:
- Mandatory cost-allocation tags (see also GOV-02 for full tagging standard):
  - `CostCenter`: Maps resource spend to a financial cost centre
  - `WorkloadName`: Identifies the application or service
  - `Environment`: `prod`, `preprod`, `uat`, `dev`, `test`, `sandbox`
  - `Owner`: Team email alias responsible for the resource
- Enforce via Azure Policy `Deny` effect in production management groups — deployments without mandatory tags must fail
- Use Azure Cost Management tag inheritance to ensure subscription and resource group tags are reflected in cost reports even when individual resources lack them
- Publish monthly cost reports broken down by `CostCenter` and `WorkloadName` to business unit owners
- Target: > 95% tag compliance on all production resource costs
**Evidence Requirements**:
- Azure Policy compliance report for tag enforcement showing production compliance percentage (target: > 95%)
- Azure Cost Management cost breakdown report filtered by `CostCenter` or `WorkloadName`
- Tag inheritance configuration screenshot in Cost Management settings
- Sample monthly cost report distributed to business unit owners
**Tags**: cost, tagging, cost-allocation, chargeback, showback, policy

---

### COST-03 — Azure Reservations and Savings Plans
**Severity**: High
**Description**:
Azure Reservations or Azure Savings Plans must be purchased for all stable, predictable production workloads to reduce compute costs. All reservation purchases must be preceded by a right-sizing exercise. A formal reservation governance process must exist.
**Guidance**:
- Identify reservation candidates using Azure Cost Management → Reservation Recommendations (minimum 7-day lookback)
- Right-size VMs before purchasing reservations — do not reserve over-provisioned SKUs
- Purchase 1-year or 3-year Azure Reservations for: Virtual Machines, Azure SQL Database, Azure Cosmos DB, Azure Databricks, App Service Plans
- For flexible workloads across multiple services, consider Azure Savings Plans (compute-level commitment) instead of per-service reservations
- Assign reservations at management group or subscription scope to maximise flexibility (avoid assigning to a single resource)
- Review reservation utilisation monthly via the Reservations utilisation dashboard — target > 80% utilisation; return or exchange under-utilised reservations
- Document all reservation purchases: service, term, scope, cost, expected savings, and approver
**Evidence Requirements**:
- Azure Cost Management Reservation Recommendations report screenshot
- Reservation purchase record for at least one Tier 1 workload
- Reservation utilisation report showing percentage utilisation of active reservations (target: > 80%)
- Reservation governance document or process log showing approval sign-off
**Tags**: cost, reservations, savings-plans, right-sizing, finops

---

### COST-04 — Non-Production Cost Optimisation
**Severity**: High
**Description**:
Non-production environments (dev, test, UAT, sandbox) must be actively optimised for cost. VMs must have auto-shutdown schedules. Spot VMs or Dev/Test pricing must be used where applicable. Environments must not run 24/7 at full production scale.
**Guidance**:
- Configure auto-shutdown for all non-production VMs via Azure DevTest Labs auto-shutdown policies or Azure Automation runbooks — default: shut down at 19:00, start at 07:30 business days only
- Use Azure Dev/Test subscription offers for non-production subscriptions to benefit from discounted compute and software rates
- Use Azure Spot VMs for stateless batch workloads, CI/CD agents, and load test environments that can tolerate eviction
- Enforce non-production VM SKU restrictions via Azure Policy — prevent large GPU or memory-optimised SKUs in dev/test without approval
- Configure environment auto-teardown for sandbox subscriptions — non-production resources unused for > 30 days should trigger an owner notification and cleanup workflow
- Scale down (not delete) non-production App Service Plans, SQL elastic pools, and AKS node pools outside business hours
**Evidence Requirements**:
- Azure Automation or DevTest Labs auto-shutdown policy screenshot for non-production VMs
- Evidence of Spot VM usage for CI/CD or batch workloads (VM properties screenshot)
- Azure Policy assignment restricting non-production VM SKUs
- Cost comparison report showing non-production vs. production cost ratio (non-prod should be significantly lower)
**Tags**: cost, non-production, auto-shutdown, spot-vms, devtest, optimisation

---

### COST-05 — Orphaned Resource Cleanup
**Severity**: High
**Description**:
Automated processes must continuously identify and clean up orphaned or idle Azure resources that are incurring cost without delivering business value. Cleanup must include a notification period before deletion.
**Guidance**:
- Define orphaned resource categories:
  - Unattached Managed Disks (not attached to any VM)
  - Unattached Public IP Addresses
  - Unused Network Interface Cards (NIC with no VM)
  - Empty Resource Groups (no resources)
  - Idle VMs (CPU < 5% and network < 1 Mbps for 14+ consecutive days per Azure Advisor)
  - Snapshots older than 90 days
  - Unused App Service Plans (no apps hosted)
  - Unused Log Analytics workspaces or Automation Accounts
- Automate detection using Azure Automation Runbooks or Azure Resource Graph queries on a weekly schedule
- Implement a soft-delete notification workflow: notify resource owner via email → 7-day response window → auto-delete if no response
- Log all deletions with resource name, type, subscription, and estimated monthly cost saving
- Report monthly total cost recovered from orphaned resource cleanup
**Evidence Requirements**:
- Azure Automation Runbook or Resource Graph query screenshot for orphaned resource detection
- Monthly orphaned resource report showing resources identified, notified, and deleted
- Cost savings log attributed to orphaned resource cleanup in the last 90 days
- Owner notification email template used in the soft-delete workflow
**Tags**: cost, orphaned-resources, cleanup, automation, runbooks, resource-graph

---

### COST-06 — FinOps Review Cadence
**Severity**: Medium
**Description**:
A monthly FinOps review must be conducted with business unit owners to review cloud spend against budget, identify optimisation opportunities, and track the progress of cost reduction initiatives.
**Guidance**:
- Schedule a fixed monthly FinOps review meeting with: FinOps lead, business unit finance owners, platform team representative, and subscription technical owners
- Agenda for each monthly review:
  1. Spend vs. budget by BU and workload (month-to-date and forecast)
  2. Top 10 cost-generating resources and services
  3. Azure Advisor cost recommendations actioned vs. pending
  4. Anomalies detected and root cause
  5. Reservation utilisation review
  6. Cost savings achieved vs. last month
  7. Next-month forecast and actions
- Track all cost optimisation actions in a shared backlog with owner, target date, and estimated saving
- Produce and distribute a monthly FinOps summary report to business unit heads and CTO/CFO
**Evidence Requirements**:
- Monthly FinOps review meeting calendar invite or recurring meeting record
- Last monthly FinOps report (anonymised if needed) showing spend vs. budget breakdown
- Cost optimisation action backlog screenshot with owner and status columns
- Cost trend chart showing month-over-month spend vs. budget for last 6 months
**Tags**: cost, finops, monthly-review, reporting, optimisation

---

### COST-07 — Cost Anomaly Detection
**Severity**: High
**Description**:
Azure Cost Management anomaly detection must be enabled across all subscriptions to proactively identify unexpected cost spikes before they result in significant budget overruns. Anomaly alerts must reach both technical and financial owners.
**Guidance**:
- Enable Azure Cost Management anomaly detection for all subscriptions (built-in feature — no additional cost)
- Configure anomaly alert emails to be sent to: subscription technical owner + FinOps team distribution list
- Set anomaly detection sensitivity to Medium or High depending on subscription spend stability
- Define an anomaly investigation SLA: anomaly alert acknowledged within 4 business hours; root cause confirmed within 24 hours; remediation within 48 hours
- Common causes to investigate: runaway VM scale-out, misconfigured autoscaling, accidental large data transfer, storage tier misconfiguration, forgotten large batch job
- Integrate anomaly alerts with Microsoft Teams or Slack via Logic App for real-time visibility
- Document every anomaly event: date, subscription, resource, root cause, and remediation action
**Evidence Requirements**:
- Azure Cost Management anomaly detection configuration screenshot showing enabled subscriptions
- Anomaly alert email screenshot demonstrating end-to-end delivery to correct recipients
- Anomaly event log for the last 90 days (date, root cause, resolution)
- Teams/Slack integration screenshot if configured
**Tags**: cost, anomaly-detection, alerts, finops, cost-management
