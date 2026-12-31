# Users can be informed of upcoming conferences featuring Microsoft Fabric when they are logged in to Fabric
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003066
FType: Users can be informed of upcoming conferences featuring Microsoft Fabric when they are logged in to Fabric is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-be-informed-of-upcoming-conferences-featuring-microsoft-fabric-when-they-are-logged-in

## Description

When this feature is enabled, users who are signed in to Fabric in your org can receive notifications in the Fabric UI about upcoming conferences that feature Microsoft Fabric. This feature has no impact on billing or security. The setting is enabled by default. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Users can be informed of upcoming conferences featuring Microsoft Fabric when they are logged in to Fabric' under Microsoft Fabric tab. Toggle to the suggested recommended value.
