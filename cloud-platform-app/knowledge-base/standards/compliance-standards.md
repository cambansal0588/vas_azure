# Category: Compliance & Regulatory

---

### COMP-01 — Microsoft Purview Compliance Manager
**Severity**: Critical
**Description**:
Microsoft Purview Compliance Manager must be deployed and actively used as the central dashboard for tracking and managing compliance posture across all applicable regulatory frameworks. Improvement actions must be assigned, tracked, and completed within defined SLAs.
**Guidance**:
- Access Compliance Manager via the Microsoft Purview compliance portal (compliance.microsoft.com)
- Configure assessments for all applicable regulatory frameworks:
  - GDPR (mandatory for any organisation processing EU personal data)
  - ISO/IEC 27001:2022
  - NIST SP 800-53 Rev. 5
  - SOC 2 Type II (if applicable to the organisation)
  - PCI DSS v4.0 (if applicable — cardholder data processing)
  - HIPAA/HITRUST (if applicable — health data)
  - Additional regional frameworks as required (FedRAMP, NIS2, etc.)
- Assign each improvement action to a named owner with a target completion date
- Set a Compliance Manager score target per framework: minimum 70% within 6 months of onboarding; target 85% steady-state
- Review Compliance Manager score and open actions monthly as part of the security operations cadence
- Use the Microsoft-managed controls section to understand what Microsoft already does vs. what the customer must do
**Evidence Requirements**:
- Compliance Manager dashboard screenshot showing active assessments per framework and current scores
- Improvement actions list with assigned owners and completion dates
- Monthly score trend report showing improvement over last 3 months
- Screenshot of Microsoft-managed controls confirmation for at least one framework
**Tags**: compliance, purview, compliance-manager, gdpr, iso27001, nist, hipaa, pci-dss

---

### COMP-02 — Regulatory Policy Initiatives at Management Group Level
**Severity**: Critical
**Description**:
Applicable regulatory compliance policy initiatives must be assigned at the appropriate management group level to enforce regulatory controls as guardrails across all relevant subscriptions. Initiative assignment must be managed as code.
**Guidance**:
- Assign the following built-in Azure Policy regulatory initiatives at the appropriate management group scope:
  - **MCSB (Microsoft Cloud Security Benchmark)**: Root management group — all subscriptions
  - **ISO/IEC 27001:2013**: Root or Landing Zones management group
  - **NIST SP 800-53 Rev. 5**: Root or Landing Zones management group
  - **PCI DSS v4**: Corp (production) management group or dedicated PCI landing zone management group
  - **HIPAA/HITRUST**: Applicable landing zone management group (health data workloads only)
  - **CIS Azure Foundations Benchmark**: Root management group
- Use `Audit` effect for newly assigned initiatives to assess baseline compliance before switching to enforcement mode
- Progress to `Deny` for critical controls within 90 days of baseline assessment
- Manage initiative assignments via IaC (Bicep/Terraform) stored in source control — do not assign manually via portal
- Review and update initiative versions when Microsoft releases new built-in initiative versions (check monthly)
**Evidence Requirements**:
- Azure Policy assignments screenshot showing regulatory initiatives at management group scopes
- Initiative compliance dashboard showing current compliance percentage per framework
- IaC source code snippet or pipeline run showing initiative assigned programmatically
- Evidence of initiative version review (last review date and version used)
**Tags**: compliance, azure-policy, regulatory-initiatives, mcsb, iso27001, pci-dss, hipaa, nist

---

### COMP-03 — Data Residency and Sovereignty Controls
**Severity**: Critical
**Description**:
All Azure resources processing or storing regulated data must be deployed only in Azure regions that comply with applicable data residency requirements. Cross-region replication must only occur to geographically compliant paired regions.
**Guidance**:
- Define an approved region list aligned to each applicable regulatory framework:
  - **GDPR**: EU personal data must remain within the EEA or countries with EU adequacy decisions — use EU Azure regions only (e.g., West Europe, North Europe, UK South, UK West)
  - **Sovereign requirements**: Some government frameworks require in-country deployment — use Azure Government or country-specific regions
- Apply `Allowed locations` Azure Policy (Deny effect) at the root management group to enforce region restrictions
- Apply a separate `Allowed locations for resource groups` policy — both are required
- For services using geo-replication (Azure SQL, Storage GRS, Cosmos DB): configure replication only to compliant paired regions
- Exceptions: Global resources (e.g., Azure Active Directory, Azure Front Door, DNS) may reside outside the approved region list — document explicitly
- Maintain a Data Residency Register documenting: data type, applicable regulation, approved regions, and current deployment region for each workload
**Evidence Requirements**:
- Azure Policy assignment screenshot showing `Allowed locations` Deny policy at root MG level
- Approved region list document with regulatory justification and sign-off date
- Data Residency Register (with sensitive fields redacted as needed)
- Azure Resource Graph query confirming zero resources deployed outside approved regions
- Geo-replication configuration screenshot for applicable PaaS services confirming compliant paired regions
**Tags**: compliance, data-residency, gdpr, sovereignty, region-restriction, policy

---

### COMP-04 — HIPAA — Business Associate Agreement and PHI Controls
**Severity**: Critical
**Description**:
Organisations that process Protected Health Information (PHI) on Azure must have a signed Business Associate Agreement (BAA) with Microsoft and must implement HIPAA-specific technical controls. PHI workloads must be isolated in dedicated landing zones.
**Guidance**:
- Obtain a signed BAA from Microsoft via the Microsoft Online Subscription Agreement (MOSA) or Enterprise Agreement — required before deploying any PHI on Azure
- PHI workloads must be deployed in dedicated subscriptions within the Corp management group, separate from non-PHI workloads
- Assign the HIPAA/HITRUST built-in Azure Policy initiative to the PHI landing zone management group
- Technical controls required:
  - Encrypt all PHI at rest using CMK (not platform-managed keys)
  - Encrypt all PHI in transit (TLS 1.2+)
  - Implement access logging for all PHI data stores (Key Vault, Storage, SQL) — stream to central Log Analytics
  - Enforce least-privilege RBAC on PHI data stores — access review quarterly
  - Implement data loss prevention (DLP) policies via Microsoft Purview to detect and alert on PHI exfiltration
  - Enable Microsoft Defender for Storage on all storage accounts containing PHI
- Only deploy PHI workloads on Azure services confirmed as HIPAA-eligible (verify against Microsoft's HIPAA compliance offerings list)
- Conduct an annual HIPAA risk assessment and document findings
**Evidence Requirements**:
- BAA confirmation or reference number (do not include the full signed document — reference the legal/compliance repository)
- HIPAA policy initiative assignment screenshot on the PHI landing zone MG
- CMK configuration screenshot for storage accounts and databases holding PHI
- Access log for a PHI data store confirming audit logging is active and streaming to Log Analytics
- Annual HIPAA risk assessment report (most recent)
**Tags**: compliance, hipaa, hipaa-hitrust, baa, phi, healthcare, data-protection

---

### COMP-05 — PCI DSS — Cardholder Data Environment Isolation
**Severity**: Critical
**Description**:
Organisations that store, process, or transmit payment cardholder data must isolate the Cardholder Data Environment (CDE) in dedicated Azure subscriptions. PCI DSS v4.0 controls must be enforced via Azure Policy and validated quarterly.
**Guidance**:
- Deploy all CDE components (payment processing applications, databases, tokenisation services) in a dedicated subscription separate from all non-payment workloads
- Assign the PCI DSS v4.0 built-in Azure Policy initiative to the CDE subscription's management group
- Network isolation requirements for the CDE:
  - CDE VNet must be a dedicated spoke with no unnecessary peering to non-CDE workloads
  - All traffic in and out of CDE must traverse Azure Firewall with explicit allow rules — default deny all
  - No internet access from CDE resources directly — all outbound via Azure Firewall with URL filtering
  - Use Private Endpoints for all PaaS services within the CDE
- Cryptographic requirements:
  - Cardholder data (PAN) must be encrypted using industry-standard algorithms (AES-256 or RSA-2048+)
  - CMK keys used for cardholder data encryption must be stored in a dedicated Key Vault with HSM backing (Azure Key Vault Managed HSM or Premium)
- Conduct quarterly vulnerability scans (ASV scans) by a PCI-approved scanning vendor
- Conduct an annual penetration test of the CDE perimeter and applications
- Maintain PCI DSS SAQ or ROC documentation updated annually
**Evidence Requirements**:
- CDE subscription isolation screenshot (dedicated subscription under appropriate MG)
- PCI DSS v4.0 Azure Policy initiative assignment and compliance percentage screenshot
- Azure Firewall rule collection screenshot showing CDE-specific strict allow rules
- CMK configuration screenshot for payment databases using Managed HSM or Key Vault Premium
- Last quarterly ASV scan report summary (sanitise sensitive findings as needed)
- Last annual penetration test executive summary
- PCI DSS compliance documentation (SAQ type and completion date)
**Tags**: compliance, pci-dss, cde, cardholder-data, network-isolation, quarterly-scan, hsm

---

### COMP-06 — GDPR — Data Subject Request (DSR) Workflow
**Severity**: High
**Description**:
Organisations processing personal data of EU residents must have a documented and tested process to respond to Data Subject Requests (DSRs) within the GDPR-mandated 30-day response window. All personal data stores must be catalogued.
**Guidance**:
- Catalogue all personal data stores using Microsoft Purview Data Map:
  - Register Azure SQL databases, Storage Accounts, Cosmos DB collections, and on-premises sources as data sources in Purview
  - Run Purview scans to automatically classify personal data (using built-in GDPR sensitivity labels)
  - Apply sensitivity labels: Personal, Personal/GDPR, Financial, etc.
- Define a documented DSR process covering:
  - **Access request**: Provide a copy of personal data held — respond within 30 days
  - **Rectification request**: Correct inaccurate personal data — respond within 30 days
  - **Erasure request (Right to be Forgotten)**: Delete personal data from all systems — respond within 30 days (note: some data may be exempt due to legal obligations)
  - **Portability request**: Provide personal data in machine-readable format — respond within 30 days
- Use Microsoft Purview DSR capabilities to search across catalogued data sources and generate discovery reports
- Test the DSR process at minimum annually — document test date, scenario, and time taken
- Define which staff roles have authority to approve and execute DSR responses (RACI)
**Evidence Requirements**:
- Microsoft Purview Data Map screenshot showing registered data sources and scanned classification results
- DSR process document with response workflow, roles, and 30-day SLA
- Evidence of at least one DSR test or real request fulfilled (with personal data redacted) confirming 30-day compliance
- Purview sensitivity label report showing classified personal data across data sources
**Tags**: compliance, gdpr, dsr, data-subject-rights, purview, data-map, personal-data

---

### COMP-07 — Audit Log Retention
**Severity**: Critical
**Description**:
Audit logs must be retained for durations that meet or exceed the requirements of all applicable regulatory frameworks. Log retention must be configured per-table in Log Analytics to balance cost and compliance requirements.
**Guidance**:
- Configure the following minimum retention periods per regulatory framework:
  - **PCI DSS**: 12 months minimum, with 3 months immediately available online (hot); remaining in archive
  - **HIPAA**: 6 years from date of creation or last effective date
  - **GDPR**: Duration of processing + any legally required retention period (typically 2–5 years post-relationship)
  - **ISO 27001**: Minimum 3 years for security-relevant logs
  - **SOC 2**: Minimum 1 year
- Where multiple frameworks apply, use the longest retention requirement
- Implement tiered retention in Log Analytics:
  - **Hot tier (interactive query)**: 90 days (included in Log Analytics pricing)
  - **Archive tier**: Up to 7 years (low-cost long-term storage; queries require rehydration)
  - **Export to Azure Storage with immutability**: For retention beyond 7 years or regulatory archive requirements
- Apply per-table retention overrides in Log Analytics for high-compliance log categories (e.g., SecurityEvent, SigninLogs)
- Enable immutable storage policies on archive storage accounts — WORM (Write Once Read Many) to prevent tampering
- Test log retrieval from archive storage at minimum annually to confirm recoverability
**Evidence Requirements**:
- Log Analytics workspace retention settings screenshot showing hot and archive tier configuration
- Per-table retention override screenshot for security-relevant tables (SecurityEvent, SigninLogs, etc.)
- Archive storage account immutability policy screenshot
- Log retrieval test evidence (e.g., Kusto query run against archived logs confirming data accessible)
- Retention policy document mapping each framework's requirement to the configured retention tier
**Tags**: compliance, audit-logs, log-retention, pci-dss, hipaa, gdpr, immutable-storage, worm
