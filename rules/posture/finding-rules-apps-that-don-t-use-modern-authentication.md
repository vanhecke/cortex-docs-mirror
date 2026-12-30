# Apps that don't use modern authentication

ID: posture/finding-rules-apps-that-don-t-use-modern-authentication
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Some third-party apps and previous versions of Office can't enforce device-based restrictions. Use this setting to block all access from these apps. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Expand the 'Policies' option SharePoint admin center. Click on the 'Access control' option. Click on the 'Site-level access restriction'. Select the suggested value for 'Apps that don't use modern authentication'. Click on the 'Save' button
