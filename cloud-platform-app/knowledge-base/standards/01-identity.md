# Category: Identity & Access Management

## ID-01 — Multi-Factor Authentication
**Severity**: Critical
**Description**: All user accounts must have multi-factor authentication enforced. No exceptions for privileged accounts.
**Guidance**:
- Enable MFA via Azure AD Conditional Access policies
- Enforce MFA for all users, not just admins
- Use phishing-resistant MFA methods (FIDO2, certificate-based) for privileged accounts
- Document any exceptions with compensating controls
**Evidence**:
- Screenshot of Conditional Access policy showing MFA enforced for all users
- MFA registration status report (target: 100%)
- List of any exceptions with documented compensating controls
**Tags**: identity,mfa,conditional-access

## ID-02 — Privileged Identity Management
**Severity**: Critical
**Description**: Privileged roles must use Just-In-Time (JIT) access via Azure AD Privileged Identity Management (PIM). No standing privileged access allowed.
**Guidance**:
- Enroll all Global Admin, User Admin, and resource-specific privileged roles in PIM
- Set maximum activation duration to 8 hours
- Require justification and approval for activation
- Configure alerts for permanent role assignments
**Evidence**:
- PIM dashboard screenshot showing eligible vs active assignments
- PIM alert configuration screenshot
- List of any permanent assignments with written justification
**Tags**: identity,pim,privileged-access

## ID-03 — Conditional Access Policies
**Severity**: High
**Description**: Conditional Access policies must enforce risk-based access controls, device compliance, and location restrictions.
**Guidance**:
- Implement sign-in risk policies (block high risk, require MFA for medium risk)
- Require compliant or hybrid Azure AD joined devices for corporate resources
- Block legacy authentication protocols
- Restrict access from untrusted locations where appropriate
**Evidence**:
- Export of all Conditional Access policies
- Sign-in logs showing policy enforcement
- Confirmation that legacy auth is blocked
**Tags**: identity,conditional-access,zero-trust

## ID-04 — External Identity Governance
**Severity**: High
**Description**: Guest and external user accounts must be governed through Azure AD Entitlement Management with periodic access reviews.
**Guidance**:
- Use Azure AD Entitlement Management for external access packages
- Configure access reviews quarterly for all guest accounts
- Remove inactive guests after 90 days of inactivity
- Restrict guest invitation permissions to admins only
**Evidence**:
- Access review configuration screenshot
- Report of active guest accounts with last sign-in dates
- Entitlement Management access package configuration
**Tags**: identity,guest-access,entitlement-management

## ID-05 — Service Principal and Managed Identity Governance
**Severity**: High
**Description**: Service principals must use Managed Identities where possible. All service principals must be inventoried and reviewed.
**Guidance**:
- Prefer Managed Identities over service principals with secrets
- Inventory all service principals and their permissions quarterly
- Remove unused service principals
- Rotate client secrets every 90 days; use certificates where possible
**Evidence**:
- Inventory of all service principals with owners identified
- Managed Identity usage report
- Secret expiry configuration screenshot
**Tags**: identity,service-principal,managed-identity
