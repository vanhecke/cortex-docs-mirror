# Users can create Fabric items

ID: posture/finding-rules-users-can-create-fabric-items
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

User has permissions or the capability to create and manage Microsoft Fabric artifacts directly within the Power BI workspace. This setting can be managed at both the tenant and the capacity levels. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'user can create Fabric items' under Microsoft Fabric tab. Toggle to the suggested recommended value for 'user can create Fabric items'
