# Microsoft Teams Asset Contains Sensitive Data that is Shared Externally

ID: posture/detection-rules-microsoft-teams-asset-contains-sensitive-data-that-is-shared-externally
Severity: High
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Microsoft Teams workspaces where files containing sensitive data are shared with external (guest) users. Organizations should restrict guest access and external sharing on the backing SharePoint/OneDrive storage.

## Response

Remediation Instructions: For channel files: open the team → 'Manage team' → 'Members' → remove guest members; then 'Files' tab → 'Manage access' → remove external entries. For chat files: OneDrive → 'Microsoft Teams Chat Files' → 'Manage access' → remove guests and external links. Alternatively, restrict tenant-wide via Teams admin center (Guest/External access) and SharePoint admin center (Policies → Sharing).
