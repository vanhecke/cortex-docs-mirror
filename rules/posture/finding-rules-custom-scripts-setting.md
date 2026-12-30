# Custom scripts setting

ID: posture/finding-rules-custom-scripts-setting
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allowing users to add scripts can give them more flexibility to customize sites, but you can't audit the scripts or block them from running after they've been added. We recommend limiting the use of custom scripts for security reasons. Recommended Value: Should be equal to [ Blocked ]

## Response

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Sites' menu from left menu bar. Click on 'Active Sites. Select a specific site on which the value need to be edited. Click on Edit then settings. Select suggested value for 'Custom scripts setting' checkbox. Click on 'Save' button.
