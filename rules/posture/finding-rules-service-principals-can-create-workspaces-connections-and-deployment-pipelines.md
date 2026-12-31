# Service principals can create workspaces, connections, and deployment pipelines
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003113
FType: Service principals can create workspaces, connections, and deployment pipelines is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/service-principals-can-create-workspaces-connections-and-deployment-pipelines

## Description

This setting allows service principals to create workspaces, connections, and deployment pipelines. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Service principals can create workspaces, connections, and deployment pipelines' under Developer settings Choose the toogle button according to the suggested recommended value .
