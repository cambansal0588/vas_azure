# Example Standard Entry

> This folder holds the source-of-truth content for golden standards.
> Each file = one category. Standards within each file will be loaded into the DB.

---

## Category: Identity & Access Management

### ID-01 — Multi-Factor Authentication
**Severity**: Critical

**Description**:
All user accounts must have multi-factor authentication enforced. No exceptions for privileged accounts.

**Guidance**:
- Enable MFA via Azure AD Conditional Access policies
- Enforce MFA for all users, not just admins
- Use phishing-resistant MFA methods (FIDO2, certificate-based) for privileged accounts
- Document any exceptions with compensating controls

**Evidence Requirements**:
- Screenshot of Conditional Access policy showing MFA enforced
- Report showing MFA registration status for all accounts (target: 100%)
- List of any exceptions with documented compensating controls

**Tags**: identity, mfa, conditional-access

---

### ID-02 — Privileged Identity Management
**Severity**: Critical

**Description**:
Privileged roles must use Just-In-Time (JIT) access via Azure AD Privileged Identity Management (PIM). No standing privileged access.

**Guidance**:
- Enroll all Global Admin, User Admin, and resource-specific privileged roles in PIM
- Set maximum activation duration to 8 hours
- Require justification and approval for activation
- Configure alerts for permanent role assignments

**Evidence Requirements**:
- PIM dashboard screenshot showing eligible vs active assignments
- PIM alert configuration screenshot
- List of any permanent assignments with justification

**Tags**: identity, pim, privileged-access

---

> Add more standards following the same format. Run the import script to load into DB.
