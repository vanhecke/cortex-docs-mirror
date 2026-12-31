# Service principals can call Fabric public APIs
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003114
FType: Service principals can call Fabric public APIs is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/service-principals-can-call-fabric-public-apis

## Description

This setting allows service principals with the appropriate roles and item permissions to call Fabric public APIs. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the Service principals can call Fabric public APIs' under Developer settings Choose the toogle button according to the suggested recommended value .
