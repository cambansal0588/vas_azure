# Category: Governance

## GOV-01 — Management Group and Subscription Structure
**Severity**: High
**Description**: Azure subscriptions must be organised under a Management Group hierarchy aligned to business units or environments with Azure Policy applied at the appropriate scope.
**Guidance**:
- Implement Management Group hierarchy: Root > Platform > Landing Zones > (Corp/Online)
- Apply Azure Policy initiatives at Management Group level
- Limit subscription owners to a maximum of 2 accounts
- Use dedicated subscriptions per workload or environment classification
**Evidence**:
- Management Group hierarchy screenshot
- Policy initiative assignments per Management Group
- Subscription owner count report
**Tags**: governance,management-groups,subscriptions

## GOV-02 — Azure Policy Compliance
**Severity**: High
**Description**: Azure Policy must be used to enforce organisational standards. Overall policy compliance must be maintained above 85%.
**Guidance**:
- Apply the Azure Security Benchmark policy initiative to all subscriptions
- Create custom policies for organisation-specific requirements
- Remediate non-compliant resources within 30 days of detection
- Review and update policy assignments quarterly
**Evidence**:
- Policy compliance dashboard screenshot (overall %)
- List of applied policy initiatives
- Non-compliance remediation tracking log
**Tags**: governance,policy,compliance

## GOV-03 — Resource Tagging
**Severity**: Medium
**Description**: All Azure resources must be tagged with mandatory tags including Owner, Environment, CostCentre, and Application.
**Guidance**:
- Enforce mandatory tags via Azure Policy (deny or audit)
- Required tags: Owner, Environment, CostCentre, Application, DataClassification
- Apply tags at resource group level and inherit to resources
- Review tag compliance monthly
**Evidence**:
- Tag policy enforcement configuration
- Tag compliance report showing % of tagged resources
- Tag taxonomy documentation
**Tags**: governance,tagging,cost-management

## GOV-04 — Cost Management and Budgets
**Severity**: Medium
**Description**: Budget alerts must be configured for all subscriptions. Cost anomaly alerts must be enabled.
**Guidance**:
- Set monthly budget alerts at 80% and 100% of expected spend per subscription
- Enable Cost Anomaly Alerts in Azure Cost Management
- Review cost reports monthly with workload owners
- Implement cost allocation tags to enable accurate chargeback
**Evidence**:
- Budget configuration per subscription screenshot
- Cost anomaly alert configuration
- Monthly cost review process documentation
**Tags**: governance,cost-management,budgets

## GOV-05 — Landing Zone Compliance
**Severity**: High
**Description**: All new workloads must be deployed into approved Landing Zones that conform to the Cloud Adoption Framework (CAF) design principles.
**Guidance**:
- Use Azure Landing Zone accelerator or equivalent for new subscriptions
- Validate Landing Zone compliance before workload onboarding
- Maintain a Landing Zone compliance register
- Review Landing Zone configurations quarterly against CAF updates
**Evidence**:
- Landing Zone architecture diagram
- Compliance checklist for each Landing Zone
- Workload onboarding approval process documentation
**Tags**: governance,landing-zone,caf

## GOV-06 — Change Management
**Severity**: Medium
**Description**: All infrastructure changes to production must go through an approved change management process with peer review.
**Guidance**:
- Use Infrastructure as Code (Bicep, Terraform) for all infrastructure changes
- Require pull request approval from at least 2 reviewers
- Deploy to non-production environments before production
- Maintain an audit log of all production changes
**Evidence**:
- IaC repository with branch protection rules screenshot
- Sample PR showing review and approval
- Azure Activity Log showing deployment history
**Tags**: governance,change-management,iac
