# Allow connections to featured tables - Except specific security groups

ID: posture/finding-rules-allow-connections-to-featured-tables-except-specific-security-groups
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Setting that allows you to disable certain features or permissions for specific security groups while enabling them for the rest of the organization. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Allow connections to featured tables' under Export and sharing settings Toggle the option as per the suggested recommended value.
