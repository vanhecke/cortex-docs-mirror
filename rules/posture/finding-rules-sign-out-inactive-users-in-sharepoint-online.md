# Sign out inactive users in SharePoint Online

ID: posture/finding-rules-sign-out-inactive-users-in-sharepoint-online
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sign out inactive users in SharePoint Online to automatically log out users after a period of inactivity, reducing the risk of unauthorized access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Microsoft 365 Admin Center: Go to SharePoint Admin Center > Policies > Access control -> Idle session sign-out. Turn on “Sign out inactive users automatically” Set a desired time for automatic sign-out and prior notice to users
