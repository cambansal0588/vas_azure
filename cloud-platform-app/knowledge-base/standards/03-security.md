# Category: Security

## SEC-01 — Microsoft Defender for Cloud
**Severity**: Critical
**Description**: Microsoft Defender for Cloud must be enabled with Defender plans activated for all applicable resource types across all subscriptions.
**Guidance**:
- Enable Defender for Cloud on all subscriptions
- Activate Defender plans for: Servers, Storage, SQL, Key Vault, Container Registries, App Service, and DNS
- Set security contact email and phone for alerts
- Maintain Secure Score above 70%
**Evidence**:
- Defender for Cloud coverage report per subscription
- Defender plans activation screenshot
- Current Secure Score dashboard screenshot
**Tags**: security,defender,secure-score

## SEC-02 — Security Information and Event Management (SIEM)
**Severity**: Critical
**Description**: Microsoft Sentinel or equivalent SIEM must be deployed and connected to all Azure log sources.
**Guidance**:
- Deploy Microsoft Sentinel on a dedicated Log Analytics Workspace
- Connect all Azure Activity Logs, Entra ID (AAD) logs, and Defender alerts
- Enable UEBA (User and Entity Behavior Analytics)
- Configure analytics rules for critical threat scenarios
- Establish an incident response process with defined SLAs
**Evidence**:
- Sentinel workspace configuration
- Data connector status (all connected)
- Sample analytics rules enabled
- Incident response runbook reference
**Tags**: security,sentinel,siem,monitoring

## SEC-03 — Key Vault for Secrets Management
**Severity**: Critical
**Description**: All secrets, keys, and certificates must be stored in Azure Key Vault. Hardcoded credentials in code or configuration are prohibited.
**Guidance**:
- Deploy dedicated Key Vaults per environment (dev, staging, prod)
- Enable soft delete and purge protection on all Key Vaults
- Use RBAC for Key Vault access (not access policies)
- Rotate all secrets every 90 days
- Enable Key Vault diagnostic logging
**Evidence**:
- Key Vault inventory with soft delete and purge protection status
- RBAC assignments on Key Vault
- Secret rotation policy configuration
- Confirmation of no hardcoded secrets in codebase (SAST scan result)
**Tags**: security,key-vault,secrets,credentials

## SEC-04 — Vulnerability Management
**Severity**: High
**Description**: All virtual machines and container images must be scanned for vulnerabilities. Critical vulnerabilities must be remediated within 30 days.
**Guidance**:
- Enable Defender for Servers on all VMs (includes integrated vulnerability scanning)
- Use Microsoft Defender for Containers for container image scanning
- Remediate Critical vulnerabilities within 30 days, High within 60 days
- Maintain a vulnerability remediation tracking register
**Evidence**:
- Defender vulnerability assessment report
- Remediation SLA compliance report
- Vulnerability tracking register
**Tags**: security,vulnerability,patching,defender

## SEC-05 — Encryption at Rest and in Transit
**Severity**: High
**Description**: All data must be encrypted at rest using platform-managed or customer-managed keys. TLS 1.2+ must be enforced for all data in transit.
**Guidance**:
- Enable encryption at rest on all storage accounts, databases, and disks
- Use Customer-Managed Keys (CMK) for sensitive data classifications
- Enforce TLS 1.2 minimum on all App Services, API Management, and storage endpoints
- Disable insecure protocols (SSLv3, TLS 1.0, TLS 1.1)
**Evidence**:
- Encryption status report for all storage and compute resources
- TLS configuration screenshot for all public endpoints
- CMK configuration for sensitive data stores
**Tags**: security,encryption,tls,cmk

## SEC-06 — Privileged Access Workstations
**Severity**: High
**Description**: Administrative access to the Azure platform must be performed from Privileged Access Workstations (PAWs) or via Azure Bastion.
**Guidance**:
- Prohibit direct RDP/SSH from the internet to any VM
- Deploy Azure Bastion in each hub VNet for secure VM access
- Enforce PAW policy for Global Admin and subscription owner access
- Enable just-in-time VM access via Defender for Cloud
**Evidence**:
- Azure Bastion deployment confirmation
- JIT VM access configuration screenshot
- NSG rules confirming no inbound RDP/SSH from internet
**Tags**: security,bastion,paw,jit-access
