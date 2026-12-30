# Allow XMLA endpoints and Analyze in Excel with on-premises semantic models

ID: posture/finding-rules-allow-xmla-endpoints-and-analyze-in-excel-with-on-premises-semantic-models
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Users in the organization can use Excel to view and interact with on-premises Power BI semantic models. This also allows connections to XMLA endpoints. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Allow XMLA endpoints and Analyze in Excel with on-premises semantic models' under Intergration settings Toggle to the suggested recommended value.
