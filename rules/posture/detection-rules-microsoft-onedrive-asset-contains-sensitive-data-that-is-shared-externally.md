# Microsoft OneDrive Asset Contains Sensitive Data that is Shared Externally

ID: posture/detection-rules-microsoft-onedrive-asset-contains-sensitive-data-that-is-shared-externally
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Microsoft OneDrive files containing sensitive data that are shared with users external to the organization. External sharing of sensitive files increases the risk of unauthorized access, data breaches, and compliance violations.

## Response

Remediation Instructions: Navigate to OneDrive and sign in. Locate the file identified as shared externally. Open 'Manage access' for the file. Remove any guest (external) users and delete any 'Anyone with the link' or external-org links. Alternatively, restrict tenant-wide via SharePoint admin center → Policies → Sharing → set OneDrive to 'Only people in your organization', then Save.
