# Category: Identity & Access Management

---

### IAM-01 — Multi-Factor Authentication (MFA)
**Severity**: Critical
**Description**:
All user accounts must have multi-factor authentication enforced via Conditional Access. No exceptions permitted for privileged accounts. Phishing-resistant methods are mandatory for accounts with elevated roles.
**Guidance**:
- Enforce MFA for all users via Azure Entra ID Conditional Access policies
- Prioritise phishing-resistant MFA methods: FIDO2 security keys, passkeys, Windows Hello for Business, or certificate-based authentication
- Block legacy authentication protocols (SMTP Auth, IMAP, POP3) which bypass MFA via a dedicated Conditional Access policy
- Note: As of October 2025, Azure enforces mandatory MFA for all Azure portal, CLI, PowerShell, and IaC access (Phase 2)
- Document any exceptions with formal risk acceptance and compensating controls
**Evidence Requirements**:
- Screenshot of Conditional Access policy showing MFA enforced for all users
- MFA registration status report showing 100% coverage
- Screenshot of Conditional Access policy blocking legacy authentication
- List of any approved exceptions with documented compensating controls and risk owner sign-off
**Tags**: identity, mfa, conditional-access, phishing-resistant, zero-trust

---

### IAM-02 — Privileged Identity Management (PIM)
**Severity**: Critical
**Description**:
No standing privileged role assignments are permitted. All elevated Azure roles (Owner, Contributor, Global Administrator, Security Administrator, User Access Administrator) must be managed through Microsoft Entra Privileged Identity Management with Just-In-Time activation.
**Guidance**:
- Enable PIM for all Azure AD and Azure resource roles
- Configure eligible assignments — never permanent assignments — for all privileged roles
- Require MFA re-authentication and justification on every PIM activation
- Set maximum activation duration to 4 hours for most roles; 1 hour for Global Administrator
- Configure PIM alerts for: permanent assignments detected, excessive activations, stale eligible assignments
- Review and remove all existing permanent Owner/Contributor/GA assignments
**Evidence Requirements**:
- PIM dashboard screenshot showing zero permanent assignments for privileged roles
- Screenshot of PIM activation settings (MFA required, justification required, max duration)
- PIM audit log showing recent JIT activations with justifications
- Report of any remaining permanent assignments with documented exception approval
**Tags**: identity, pim, jit-access, privileged-access, zero-standing-access

---

### IAM-03 — Conditional Access Policy Coverage
**Severity**: Critical
**Description**:
A comprehensive set of Conditional Access policies must be in place covering all users, all cloud apps, and all access scenarios. Policies must enforce device compliance, sign-in risk controls, and location-based restrictions.
**Guidance**:
- Implement the following minimum Conditional Access policies:
  - Require MFA for all users on all cloud apps
  - Block legacy authentication protocols
  - Require compliant or Hybrid Azure AD joined device for corporate resource access
  - Block access from high-risk sign-in locations (configure named locations)
  - Enforce sign-in risk policy: block High-risk sign-ins, require MFA for Medium-risk
  - Enforce user risk policy: require password change for High-risk users
  - Apply stricter controls for admin accounts (require compliant device + FIDO2)
- Use report-only mode before enforcing new policies to assess impact
- Review CA policies at minimum quarterly
**Evidence Requirements**:
- Export of all Conditional Access policies (JSON or screenshot of each policy)
- Sign-in logs showing legacy authentication attempts blocked
- Screenshot of named locations configuration
- CA policy gap analysis report or named locations coverage review
**Tags**: identity, conditional-access, device-compliance, sign-in-risk, zero-trust

---

### IAM-04 — Administrative Identity Separation
**Severity**: Critical
**Description**:
All users with privileged Azure or Entra ID roles must use dedicated, cloud-only administrative accounts separate from their daily-use identity. Admin accounts must not be used for email, web browsing, or general productivity tasks.
**Guidance**:
- Create dedicated admin accounts with a clearly identifiable UPN format (e.g., `a-firstname.lastname@domain.com` or `admin-firstname@domain.onmicrosoft.com`)
- Admin accounts must be cloud-only (not synced from on-premises AD)
- Apply a dedicated Conditional Access policy to admin accounts: require FIDO2/passkey + compliant device
- Admin accounts must not have Microsoft 365 licenses (no mailbox, no Teams, no SharePoint access)
- Separate admin accounts must be used for: Azure portal, Entra ID admin centre, Microsoft 365 admin centre, PIM activations
**Evidence Requirements**:
- List of all users with privileged roles, showing they are using dedicated admin accounts (not daily-use UPNs)
- Conditional Access policy screenshot targeting the admin account scope
- Confirmation that admin accounts have no M365 productivity licenses assigned
**Tags**: identity, admin-separation, cloud-only-accounts, privileged-access

---

### IAM-05 — Azure RBAC — Least Privilege and Group-Based Assignment
**Severity**: High
**Description**:
Azure role-based access control must follow the principle of least privilege. Permissions must be assigned to Entra ID security groups, not individual users. Custom roles must only be created when built-in roles are insufficient.
**Guidance**:
- Assign Azure RBAC roles to Entra ID groups, never directly to individual user accounts
- Apply roles at the narrowest appropriate scope (resource group or resource, not subscription) unless subscription-level scope is explicitly required
- Do not assign Owner at subscription scope to individuals — use Contributor or a custom role with specific permissions
- Avoid using built-in roles that are broader than required (e.g., do not assign Contributor when Reader + a specific action role is sufficient)
- Custom roles must be documented with a justification, stored in source control, and reviewed annually
- Run Azure Advisor access recommendations and act on over-permissive assignments
**Evidence Requirements**:
- Azure RBAC role assignment export showing group-based (not individual) assignments
- Evidence that no subscription-level Owner assignments exist for individual users (outside break-glass)
- List of custom roles with justification documentation
- Azure Advisor recommendations screenshot showing access category actioned
**Tags**: identity, rbac, least-privilege, group-based-access, azure-roles

---

### IAM-06 — Managed Identities for Service Authentication
**Severity**: Critical
**Description**:
All Azure services and workloads that authenticate to other Azure services must use System-Assigned or User-Assigned Managed Identities. Storage of service principal secrets, passwords, or connection strings in code, configuration files, pipeline variables, or Key Vault is prohibited where Managed Identities are a viable alternative.
**Guidance**:
- Enable System-Assigned Managed Identity on all Azure services that support it (VMs, App Services, Functions, AKS, Logic Apps, etc.)
- Use User-Assigned Managed Identities when the same identity must be shared across multiple resources
- Grant the Managed Identity only the minimum RBAC permissions required for its function
- For CI/CD pipelines (Azure DevOps, GitHub Actions), use OIDC Workload Identity Federation — never store service principal client secrets in pipeline variables
- Run Microsoft Defender for Cloud identity recommendations to detect workloads still using SP secrets
- Rotate any existing service principal secrets immediately and plan migration to Managed Identity
**Evidence Requirements**:
- Inventory of Azure resources showing Managed Identity enabled vs. service principal usage
- Screenshot or policy compliance report confirming no secrets stored in pipeline variables
- Azure DevOps/GitHub Actions service connection configuration showing OIDC (not client secret)
- Key Vault access policy / RBAC showing Managed Identities as the primary accessor
**Tags**: identity, managed-identity, service-principal, oidc, workload-identity, devops

---

### IAM-07 — Access Reviews
**Severity**: High
**Description**:
Recurring access reviews must be configured for all privileged role assignments, Entra ID group memberships, and application access. Reviews must be automated via Microsoft Entra ID Governance and completed on a defined cadence.
**Guidance**:
- Configure quarterly access reviews for: all Azure privileged roles (via PIM), all Entra ID groups used for RBAC, and all enterprise application assignments
- Assign reviewers at the business owner level (not just IT)
- Configure auto-revoke on non-response within the review window (default: 7–14 days)
- Use Entra ID Governance Entitlement Management for access packages where multiple resource permissions need to be granted together
- Track and report review completion rates — target 100% completion within review window
- Retain access review history for a minimum of 12 months for audit purposes
**Evidence Requirements**:
- Screenshot of configured access reviews in Entra ID Governance showing cadence and reviewer assignment
- Access review completion report for the last review cycle (target: 100%)
- Evidence of access removals actioned from review outcomes
- Entitlement Management catalogue screenshot (if applicable)
**Tags**: identity, access-reviews, entitlement-management, governance, entra-id-governance

---

### IAM-08 — Break-Glass Emergency Access Accounts
**Severity**: Critical
**Description**:
A minimum of two break-glass (emergency access) Global Administrator accounts must be maintained in the Entra ID tenant for use only in the event of a complete identity system failure or tenant lockout scenario.
**Guidance**:
- Create two cloud-only break-glass accounts with UPNs clearly identifiable as emergency accounts
- Break-glass accounts must be excluded from all Conditional Access policies (MFA, device compliance, etc.)
- Break-glass accounts must NOT be used for any day-to-day administration
- Credentials must be stored in a geographically distributed, offline secure location (e.g., physical safe, hardware token) — never in a password manager or digital secret store accessible online
- Configure an Azure Monitor alert that fires immediately when either break-glass account signs in — route to P1 incident
- Review break-glass accounts quarterly to ensure they remain accessible and credentials are valid
**Evidence Requirements**:
- Confirmation that two break-glass accounts exist and are excluded from all CA policies
- Azure Monitor alert rule screenshot showing break-glass sign-in alert configured
- Evidence that credentials are stored offline (process documentation; no credential detail required)
- Last quarterly review log confirming accounts are functional
**Tags**: identity, break-glass, emergency-access, global-admin, monitoring

---

### IAM-09 — Entra ID Log Centralisation
**Severity**: High
**Description**:
All Microsoft Entra ID logs (sign-in logs, audit logs, identity protection events, provisioning logs) must be streamed to the centralised Log Analytics workspace in the Management subscription for security monitoring and compliance purposes.
**Guidance**:
- Configure Entra ID diagnostic settings to export to the central Log Analytics workspace
- Enable all log categories: SignInLogs, AuditLogs, NonInteractiveUserSignInLogs, ServicePrincipalSignInLogs, ManagedIdentitySignInLogs, ProvisioningLogs, RiskyUsers, UserRiskEvents
- Retain Entra ID logs for a minimum of 90 days hot (Log Analytics) and 1 year archive
- Create Microsoft Sentinel analytics rules for: impossible travel, mass failed sign-ins, privileged role activation outside business hours, and legacy auth attempts
- Connect Entra ID to Microsoft Sentinel via the Entra ID data connector
**Evidence Requirements**:
- Screenshot of Entra ID diagnostic settings showing all log categories streaming to Log Analytics
- Log Analytics workspace query confirming Entra ID logs are ingested and current
- Screenshot of Sentinel data connector status for Entra ID showing connected
- List of active Sentinel analytics rules covering Entra ID threat scenarios
**Tags**: identity, entra-logs, log-analytics, sentinel, monitoring, audit-logs
