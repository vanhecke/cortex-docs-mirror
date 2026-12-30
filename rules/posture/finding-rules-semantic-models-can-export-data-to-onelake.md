# Semantic models can export data to OneLake

ID: posture/finding-rules-semantic-models-can-export-data-to-onelake
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Semantic models configured for OneLake integration can send import tables to OneLake. Once the data is in OneLake, users can include the exported tables in Fabric items, including lakehouses and warehouses. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Semantic models can export data to OneLake' under Intergration settings Toggle to the suggested recommended value.
