# Service principals can access read-only admin APIs

ID: posture/finding-rules-service-principals-can-access-read-only-admin-apis
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Web apps registered in Microsoft Entra ID can use service principals, rather than user credentials, to authenticate to read-only admin APIs. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'service principals to create and use profiles' under Admin API settings Choose the toogle button according to the suggested recommended value .
