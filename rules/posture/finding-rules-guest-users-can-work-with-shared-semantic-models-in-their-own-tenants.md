# Guest users can work with shared semantic models in their own tenants

ID: posture/finding-rules-guest-users-can-work-with-shared-semantic-models-in-their-own-tenants
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Authorized guest users can discover semantic models shared with them in the OneLake data hub (in Power BI Desktop), and then work with these semantic models in their own Power BI tenants. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Guest users can work with shared semantic models in their own tenants' under Export and sharing settings Toggle to the suggested recommended value.
