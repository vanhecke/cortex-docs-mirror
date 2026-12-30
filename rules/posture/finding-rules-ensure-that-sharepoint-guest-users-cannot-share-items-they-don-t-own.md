# Ensure that SharePoint guest users cannot share items they don't own

ID: posture/finding-rules-ensure-that-sharepoint-guest-users-cannot-share-items-they-don-t-own
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Ensure that SharePoint guest users cannot share items they don't own to prevent unauthorized sharing and maintain control over shared content. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To set SharePoint sharing settings, use the Microsoft 365 Admin Center: Under Admin centers select SharePoint. Expand Policies then select Sharing. Expand More external sharing settings, uncheck Allow guests to share items they don't own. Click Save.
