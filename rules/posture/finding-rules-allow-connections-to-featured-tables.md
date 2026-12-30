# Allow connections to featured tables

ID: posture/finding-rules-allow-connections-to-featured-tables
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Users in the organization can access and perform calculations on data from featured tables. Featured tables are defined in the modeling view in Power BI Desktop and made available through data types gallery of Excel. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Allow connections to featured tables' under Export and sharing settings Toggle to the suggested recommended value.
