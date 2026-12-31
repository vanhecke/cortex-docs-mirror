# Guest users can browse and access Fabric content
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003076
FType: Guest users can browse and access Fabric content is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/guest-users-can-browse-and-access-fabric-content

## Description

Users can invite guest users to browse and request access to Fabric content. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Guest users can browse and access Fabric content' under Export and sharing settings Toggle to the suggested recommended value.
