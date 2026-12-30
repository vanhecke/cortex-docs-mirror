# Enable granular access control for all data connections

ID: posture/finding-rules-enable-granular-access-control-for-all-data-connections
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enforce strict access control for all data connection types. When this is turned on, shared items will be disconnected from data sources if they're edited by users who don't have permission to use the data connections. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Enable granular access control for all data connections' under Intergration settings Toggle to the suggested recommended value.
