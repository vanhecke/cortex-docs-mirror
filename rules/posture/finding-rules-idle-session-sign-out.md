# Idle session sign-out

ID: posture/finding-rules-idle-session-sign-out
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Warn and then sign out users on unmanaged devices after a period of inactivity. This setting applies when users don't select to stay signed in. Recommended Value: Should be equal to [ 3600 ]

## Response

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Expand the 'Policies' option SharePoint admin center. Click on the 'Access control' option. Click on the 'Idle session sign-out settings. Select the suggested value for 'Idle session sign-out'. Click on the 'Save' button
