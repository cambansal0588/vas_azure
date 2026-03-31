# Category: Security

---

### SEC-01 — Microsoft Defender for Cloud Coverage
**Severity**: Critical
**Description**:
Microsoft Defender for Cloud must be enabled across all Azure subscriptions with relevant workload protection plans active. Enablement must be enforced via Azure Policy to ensure all new subscriptions are automatically enrolled.
**Guidance**:
- Enable Defender for Cloud (Standard/Defender plans) on all subscriptions — do not rely on the free tier alone
- Activate the following Defender plans based on workload types present:
  - Defender for Servers (Plan 2 for production)
  - Defender for Databases (Azure SQL, Open-Source DBs, Cosmos DB as applicable)
  - Defender for Storage
  - Defender for Containers (if AKS or Container Registry in use)
  - Defender for App Service
  - Defender for Key Vault
  - Defender for DNS
- Use Azure Policy (`DeployIfNotExists`) to automatically enable Defender plans on new subscriptions
- Connect Defender for Cloud to Microsoft Sentinel via the data connector
**Evidence Requirements**:
- Defender for Cloud coverage dashboard screenshot showing all subscriptions enrolled
- List of active Defender plans per subscription
- Azure Policy compliance report showing Defender deployment policy in Deny/DINE mode
- Defender for Cloud to Sentinel connector status screenshot
**Tags**: security, defender-for-cloud, cspm, cwpp, policy

---

### SEC-02 — Microsoft Sentinel Deployment and Isolation
**Severity**: Critical
**Description**:
Microsoft Sentinel must be deployed in a dedicated Security subscription, separate from operational workloads. Sentinel must ingest logs from all platform and workload landing zones, with active analytics rules and automated response playbooks.
**Guidance**:
- Deploy Sentinel workspace in a dedicated Security subscription under the Platform management group
- Isolation prevents operational teams from modifying or querying security telemetry
- Connect all key data sources:
  - Azure Activity Logs (all subscriptions)
  - Microsoft Entra ID logs
  - Defender for Cloud alerts
  - Azure Firewall logs
  - Network Security Group flow logs
  - Microsoft 365 Defender (if applicable)
- Enable scheduled analytics rules for MITRE ATT&CK-aligned threat detection
- Create at minimum the following automation playbooks: isolate compromised VM, revoke user session tokens, notify SOC on P1 alert
- Assign RBAC: Security Operations team has `Microsoft Sentinel Contributor`; platform team has read-only
**Evidence Requirements**:
- Screenshot confirming Sentinel is deployed in a dedicated Security subscription
- Sentinel data connector status page showing all required connectors as "Connected"
- List of active analytics rules with MITRE ATT&CK mapping
- Screenshot of at least one automated playbook (Logic App) configured for response actions
- RBAC assignment screenshot for the Sentinel workspace
**Tags**: security, sentinel, siem, soar, dedicated-subscription, threat-detection

---

### SEC-03 — Encryption at Rest
**Severity**: Critical
**Description**:
All data stored in Azure must be encrypted at rest. Sensitive and regulated data (PII, PHI, cardholder data, financial records) must use Customer-Managed Keys (CMK) stored in Azure Key Vault. Platform-managed keys are acceptable only for non-sensitive workloads.
**Guidance**:
- Azure platform-managed encryption (enabled by default) is the minimum baseline for all storage
- For workloads classified as Confidential or above, enforce CMK using Azure Key Vault
  - Azure Storage: enable CMK via Key Vault integration
  - Azure SQL / Managed Instance: enable Transparent Data Encryption (TDE) with CMK
  - Azure Disk Encryption (ADE) or Server-Side Encryption with CMK for VM disks
  - Azure Backup: enable encryption with CMK for Recovery Services Vaults
- Store CMK keys in a Key Vault with soft-delete and purge protection enabled
- Apply Azure Policy (Deny) to enforce CMK on storage accounts and databases in production
- Rotate CMK keys annually or on suspected compromise
**Evidence Requirements**:
- Azure Policy compliance report showing encryption-at-rest policies are enforced
- Screenshot of Key Vault showing keys used for CMK with soft-delete and purge protection enabled
- Evidence that production storage accounts, SQL databases, and VM disks use CMK (portal screenshots or Azure Resource Graph query)
- Key rotation log or schedule documented
**Tags**: security, encryption, cmk, key-vault, data-protection, tde

---

### SEC-04 — Encryption in Transit
**Severity**: Critical
**Description**:
All data in transit within and to/from Azure must be encrypted using TLS 1.2 or higher. TLS 1.0 and 1.1 must be disabled. HTTP-only endpoints are prohibited in production environments.
**Guidance**:
- Apply Azure Policy (Deny) to block creation of storage accounts or services with minimum TLS below 1.2
- Enforce HTTPS-only on all Azure App Services, Function Apps, and API Management instances
- Configure Azure Application Gateway and Azure Front Door to accept TLS 1.2+ only; disable TLS 1.0/1.1 and weak cipher suites
- For internal service-to-service communication within AKS or VMs, enforce mTLS where feasible
- Disable `allowBlobPublicAccess` and `enableHttpsTrafficOnly=false` on all storage accounts
- Test TLS configuration with tools such as SSL Labs or Azure's built-in TLS assessment
**Evidence Requirements**:
- Azure Policy compliance report showing minimum TLS version enforced across applicable resources
- App Service HTTPS-only setting screenshot for all production App Services
- Application Gateway / Front Door TLS policy screenshot showing TLS 1.2+ only
- SSL Labs or equivalent scan results for public-facing endpoints (target: A or A+)
**Tags**: security, encryption, tls, https, in-transit, data-protection

---

### SEC-05 — Incident Response Plan and Testing
**Severity**: Critical
**Description**:
A documented Azure cloud security incident response plan must exist, covering the full lifecycle: detection, triage, containment, eradication, recovery, and post-incident review. The plan must be tested at minimum annually via tabletop simulation.
**Guidance**:
- Document the incident response plan covering:
  - Roles and responsibilities (RACI: Security Operations, Platform Team, Application Owner, Legal, Communications)
  - Escalation paths and communication channels (including out-of-hours contacts)
  - Evidence handling and chain of custody procedures
  - Decision authority for containment actions (e.g., who can isolate a subscription)
- Implement automated containment playbooks in Microsoft Sentinel for high-severity incidents:
  - Isolate a compromised VM (remove from NSG / apply quarantine NSG)
  - Revoke all active sessions for a compromised user account
  - Quarantine a suspicious storage blob
  - Block a malicious IP at Azure Firewall level
- Conduct tabletop simulations at minimum annually; document outcomes and improvements
- Measure and track Mean Time to Detect (MTTD) and Mean Time to Respond (MTTR)
**Evidence Requirements**:
- Incident response plan document (current version, signed off by CISO or equivalent)
- Screenshots of Sentinel automation playbooks for containment actions
- Tabletop simulation report from the last 12 months showing scenario, participants, and findings
- MTTD and MTTR metrics tracked in a dashboard or report
**Tags**: security, incident-response, playbooks, sentinel, mttd, mttr, tabletop

---

### SEC-06 — Microsoft Secure Score Tracking
**Severity**: High
**Description**:
Microsoft Defender for Cloud Secure Score must be actively monitored across all subscriptions. A minimum target score must be defined per subscription tier, with a remediation cadence for high-severity recommendations.
**Guidance**:
- Define minimum Secure Score targets per subscription tier:
  - Production subscriptions: ≥ 80%
  - Non-production subscriptions: ≥ 60%
  - Platform subscriptions: ≥ 85%
- Review Secure Score weekly as part of platform operations
- Assign remediation ownership for each recommendation category to a named team or individual
- High-severity Secure Score recommendations must be remediated within 30 days of identification
- Track Secure Score trend over time; include in monthly security reporting
- Prioritise recommendations affecting: identity (highest weight), internet exposure, and data protection
**Evidence Requirements**:
- Defender for Cloud Secure Score dashboard screenshot showing current score per subscription
- Secure Score trend report showing improvement over the last 3 months
- Open high-severity recommendation list with assigned owners and target remediation dates
- Evidence that score targets are documented and agreed with security stakeholders
**Tags**: security, secure-score, defender-for-cloud, posture-management, remediation

---

### SEC-07 — Microsoft Cloud Security Benchmark (MCSB) Compliance
**Severity**: High
**Description**:
The Microsoft Cloud Security Benchmark (MCSB) initiative must be assigned at the root management group level to establish a security baseline across all subscriptions. Compliance must be tracked and maintained above defined thresholds.
**Guidance**:
- Assign the MCSB built-in Azure Policy initiative at the root management group (not individual subscriptions) to ensure all subscriptions inherit the baseline
- MCSB maps to CIS Azure Foundations, NIST SP 800-53, ISO 27001, and SOC 2 — providing multi-framework coverage from a single assignment
- Review MCSB compliance dashboard in Defender for Cloud monthly
- Target ≥ 85% compliance on MCSB controls for production subscriptions
- Remediate all "High" severity MCSB findings within 30 days; "Medium" within 90 days
- Do not suppress findings without documented compensating controls and risk owner sign-off
**Evidence Requirements**:
- Azure Policy screenshot showing MCSB initiative assigned at root management group
- Defender for Cloud regulatory compliance dashboard showing MCSB compliance percentage
- Open MCSB findings list with severity and assigned remediation owners
- Evidence that suppressions (if any) have documented risk acceptance
**Tags**: security, mcsb, policy-initiative, compliance-baseline, cis, nist

---

### SEC-08 — Azure DDoS Protection Standard
**Severity**: High
**Description**:
Azure DDoS Protection Standard must be enabled on all hub virtual networks hosting production public-facing workloads. DDoS Basic (default) is insufficient for production internet-exposed resources.
**Guidance**:
- Enable DDoS Protection Standard on the hub VNet in the Connectivity subscription
- DDoS Standard protection is inherited by all resources in VNets peered to the protected hub
- DDoS Standard is NOT required for development, test, or sandbox environments (cost saving)
- Configure DDoS diagnostic logging to stream to the central Log Analytics workspace
- Enable DDoS attack alerts via Azure Monitor — route P1 alerts to the on-call security team
- Review DDoS Protection metrics dashboards after any suspected DDoS event
- Note: DDoS Protection Standard is priced per protected VNet — plan cost budgets accordingly
**Evidence Requirements**:
- Azure portal screenshot showing DDoS Protection Standard enabled on the hub VNet(s)
- DDoS diagnostic settings screenshot confirming logs stream to Log Analytics
- Azure Monitor alert rule screenshot for DDoS attack detection
- List of VNets protected vs. unprotected with justification for any unprotected production VNets
**Tags**: security, ddos, ddos-standard, hub-vnet, network-security

---

### SEC-09 — Security Posture Drift Detection
**Severity**: High
**Description**:
Automated drift detection must be in place to identify and alert on deviations from the security baseline. Policy compliance must be continuously assessed, and any drift must trigger a remediation workflow within defined SLAs.
**Guidance**:
- Use Azure Policy continuous compliance assessment (evaluation runs every 24 hours by default; trigger on-demand after major deployments)
- Configure Azure Policy change alerts to notify the security team when compliance percentage drops below threshold
- Integrate policy compliance data into the central security dashboard in Sentinel or Azure Monitor Workbooks
- Set compliance SLA targets:
  - Critical policy violations: remediate within 24 hours
  - High policy violations: remediate within 7 days
  - Medium policy violations: remediate within 30 days
- Embed compliance pre-flight checks in CI/CD pipelines using tools such as Checkov, tfsec, or PSRule for Azure — pipeline fails on critical violations
- Track and report on compliance trend weekly
**Evidence Requirements**:
- Azure Policy compliance dashboard screenshot showing current compliance percentage by initiative
- Azure Monitor alert rule for compliance percentage degradation
- CI/CD pipeline screenshot showing IaC security scanning step with pass/fail gate
- Compliance trend report over the last 4 weeks
**Tags**: security, drift-detection, policy-compliance, devsecops, ci-cd, posture-management
