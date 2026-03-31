# Category: Data & Compliance

## DAT-01 — Data Classification
**Severity**: High
**Description**: All data assets must be classified according to the organisational data classification policy. Microsoft Purview must be used for data discovery and classification.
**Guidance**:
- Define data classification tiers: Public, Internal, Confidential, Restricted
- Enable Microsoft Purview for automated data discovery and labelling
- Apply sensitivity labels to all Microsoft 365 and Azure data assets
- Review data classification annually
**Evidence**:
- Data classification policy document
- Microsoft Purview scan results and classification coverage
- Sensitivity label configuration screenshot
**Tags**: data,classification,purview,compliance

## DAT-02 — Data Residency
**Severity**: High
**Description**: Data must reside in approved Azure regions that comply with regulatory and organisational data residency requirements.
**Guidance**:
- Document data residency requirements per workload and data type
- Enforce permitted regions via Azure Policy (allowed locations)
- Ensure geo-replication targets are also compliant regions
- Review data residency annually or upon regulatory changes
**Evidence**:
- Data residency requirements document per workload
- Azure Policy enforcing allowed regions
- Geo-replication configuration with region confirmation
**Tags**: data,residency,compliance,regions

## DAT-03 — Data Retention and Deletion
**Severity**: Medium
**Description**: Data retention policies must be defined and enforced. Data must be securely deleted at end of retention period.
**Guidance**:
- Define retention periods per data classification and regulatory requirements
- Configure Azure Storage lifecycle management policies
- Enable Log Analytics workspace retention policies
- Use Azure Purview Data Lifecycle Management for structured data
- Document secure deletion process and verify quarterly
**Evidence**:
- Data retention schedule per data type
- Storage lifecycle policy configuration
- Log Analytics retention configuration
- Quarterly deletion verification log
**Tags**: data,retention,lifecycle,deletion

## DAT-04 — Privacy and GDPR
**Severity**: High
**Description**: Personal data processing must comply with applicable privacy regulations (GDPR). A Data Protection Impact Assessment must be conducted for new personal data processing activities.
**Guidance**:
- Conduct DPIA for any new personal data processing
- Maintain a Record of Processing Activities (ROPA)
- Implement data subject rights processes (access, erasure, portability)
- Appoint a Data Protection Officer if required
- Review privacy controls annually
**Evidence**:
- ROPA documentation
- DPIA for high-risk processing activities
- Data subject rights fulfilment process documentation
**Tags**: data,privacy,gdpr,dpia

## DAT-05 — Database Security
**Severity**: High
**Description**: All Azure databases must have auditing enabled, Advanced Threat Protection active, and access restricted to authorised services only via Private Endpoints.
**Guidance**:
- Enable Azure SQL Auditing to Log Analytics for all databases
- Enable Microsoft Defender for SQL (Advanced Threat Protection)
- Restrict database access via Private Endpoints only (no public access)
- Use Azure AD authentication; disable SQL authentication where possible
- Review database access permissions quarterly
**Evidence**:
- SQL Auditing configuration screenshot
- Defender for SQL activation confirmation
- Private endpoint configuration per database
- Azure AD authentication enabled confirmation
**Tags**: data,database,sql,auditing,threat-protection
