# Limit external sharing by domain

ID: posture/finding-rules-limit-external-sharing-by-domain
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This is useful if you want to limit sharing with particular partners, or help prevent sharing with people at certain organizations. The organization-level setting on this page affects all SharePoint sites and each user's OneDrive. To use this setting, list the domains (maximum of 5000) in the box, using the format domain.com. To list multiple domains, press Enter after adding each domain. Recommended Value: Should be equal to [ 1 ]

## Response

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on sharing under policies. Select suggested value for 'Limit external sharing by domain' checkbox. Click on 'Save' button.
