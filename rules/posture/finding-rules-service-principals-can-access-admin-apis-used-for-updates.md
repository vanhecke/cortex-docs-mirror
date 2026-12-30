# Service principals can access admin APIs used for updates

ID: posture/finding-rules-service-principals-can-access-admin-apis-used-for-updates
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Web apps registered in Microsoft Entra ID can use service principals, rather than user credentials, to authenticate to admin APIs used for updates. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the Allow 'Service principals can access admin APIs used for updates' under Admin API settings Choose the toogle button according to the suggested recommended value .
