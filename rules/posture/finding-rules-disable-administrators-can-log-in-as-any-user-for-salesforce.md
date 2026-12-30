# Disable Administrators Can Log In As Any User for Salesforce

ID: posture/finding-rules-disable-administrators-can-log-in-as-any-user-for-salesforce
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prevent administrators from logging in as any user in Salesforce to enhance security and protect user privacy. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From Setup, enter Login Access Policies in the Quick Find box, then select Login Access Policies. Deselect Administrators Can Log in as Any User.
