# Users can create Fabric items
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003064
FType: Users can create Fabric items is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-create-fabric-items

## Description

User has permissions or the capability to create and manage Microsoft Fabric artifacts directly within the Power BI workspace. This setting can be managed at both the tenant and the capacity levels. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'user can create Fabric items' under Microsoft Fabric tab. Toggle to the suggested recommended value for 'user can create Fabric items'
