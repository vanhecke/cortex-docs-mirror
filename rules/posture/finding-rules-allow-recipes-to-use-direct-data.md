# Allow recipes to use direct data

ID: posture/finding-rules-allow-recipes-to-use-direct-data
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Direct data for recipes in Salesforce Data Pipelines lets your recipes access data in Salesforce objects that you don't sync. When you use direct data, the latest data is pulled directly from the Salesforce object with each recipe run, bypassing the data sync step. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: From Setup, in the Quick Find box, enter Analytics, and then select Settings. Deselect Allow recipes to use direct data.
