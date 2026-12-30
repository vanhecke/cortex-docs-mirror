# Microsoft Teams Asset Contains Sensitive Data that is Publicly Exposed

ID: posture/detection-rules-microsoft-teams-asset-contains-sensitive-data-that-is-publicly-exposed
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Microsoft Teams workspaces (channels/personal chats) where files containing sensitive data are publicly accessible via 'Anyone with the link' on the backing SharePoint/OneDrive storage. Organizations should enforce strict sharing policies to prevent public exposure of sensitive content.

## Response

Remediation Instructions: Locate the file in the Teams channel Files tab (channel files live in SharePoint) or in OneDrive → 'Microsoft Teams Chat Files' (chat files). Open 'Manage access' on the file and delete any 'Anyone with the link' entries. Restrict remaining links to 'Specific people' or 'People in '. Alternatively, restrict tenant-wide via SharePoint admin center → Policies → Sharing and Teams admin center → Users → Guest/External access.
