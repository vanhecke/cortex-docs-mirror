# Exclude specific sites from this policy

ID: posture/finding-rules-exclude-specific-sites-from-this-policy
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When configuring a Site Lifecycle Management policy in SharePoint Advanced Management, you have the option to exclude up to 100 specific sites by URL from the policy scope. This ensures that these sites will not be monitored or affected by the inactivity policy, regardless of their activity status. Recommended Value: Should not be equal to [ ]

## Response

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Site lifecycle management' from left menu bar. Click on 'Scope and Edit Scope. Select suggested value for 'Exclude specific sites from this policy' checkbox. Click on 'Save' button.
