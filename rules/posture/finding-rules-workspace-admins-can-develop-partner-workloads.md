# Workspace admins can develop partner workloads
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003139
FType: Workspace admins can develop partner workloads is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/workspace-admins-can-develop-partner-workloads

## Description

Workspace admins can develop partner workloads with a local machine development environment. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Workspace admins can develop partner workloads' under Additional Workloads Choose the toogle button according to the suggested recommended value .
