# O365 Tenant with SharePoint Guest Resharing Enabled

ID: posture/detection-rules-o365-tenant-with-sharepoint-guest-resharing-enabled
Severity: Medium
Type: Detection
MITRE: T1133 (T1133) (T1133)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects Office 365 tenants where SharePoint guest resharing is enabled. Allowing external users to re-share content can result in data leakage, unauthorized access, and diminished control over information flow. Disabling guest resharing is a key step in maintaining data security and compliance in collaborative environments.

## Response

Manual steps: Microsoft 365 Tenant - Disable guest resharing in SharePoint Online: Go to the Microsoft 365 admin center and sign in with admin credentials. In the left navigation, expand Admin centers and select SharePoint. In the SharePoint admin center, select Policies → Sharing. Scroll down to the More external sharing settings section. Uncheck the option Allow guests to share items they don’t own. Click Save to apply the changes.
