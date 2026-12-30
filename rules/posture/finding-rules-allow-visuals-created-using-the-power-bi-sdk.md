# Allow visuals created using the Power BI SDK

ID: posture/finding-rules-allow-visuals-created-using-the-power-bi-sdk
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Users in the organization can add, view, share, and interact with visuals imported from AppSource or from a file. Visuals allowed in the "Organizational visuals" page are not affected by this setting. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the Users can create 'Allow visuals created using the Power BI SDK' under Power BI Visuals settings Toggle to the suggested recommended value.
