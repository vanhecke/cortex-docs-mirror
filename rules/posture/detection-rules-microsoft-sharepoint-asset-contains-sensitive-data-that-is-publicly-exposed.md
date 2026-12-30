# Microsoft SharePoint Asset Contains Sensitive Data that is Publicly Exposed

ID: posture/detection-rules-microsoft-sharepoint-asset-contains-sensitive-data-that-is-publicly-exposed
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Microsoft SharePoint document library items that are publicly accessible and contain sensitive data. Public ('Anyone with the link') sharing of files containing sensitive information increases the risk of unauthorized access, data breaches, and compliance violations. Organizations should enforce strict sharing policies to limit access to verified users only and prevent public exposure of sensitive content.

## Response

Remediation Instructions: Navigate to the SharePoint site and sign in. Locate the file identified as publicly accessible. Open 'Manage access' for the file. Delete any 'Anyone with the link' entry to revoke public access. Restrict remaining links to 'People in ' or 'Specific people'. Alternatively, restrict tenant-wide via SharePoint admin center → Sites → Active sites → select site → Policies → Sharing, set site to 'Only people in your organization', and default link type to 'Specific people'.
