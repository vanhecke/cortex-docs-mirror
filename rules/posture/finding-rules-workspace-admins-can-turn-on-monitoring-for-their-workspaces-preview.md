# Workspace admins can turn on monitoring for their workspaces (preview)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003110
FType: Workspace admins can turn on monitoring for their workspaces (preview) is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/workspace-admins-can-turn-on-monitoring-for-their-workspaces-preview

## Description

Workspace admins can turn on monitoring for their workspaces. When a workspace admin turns on monitoring, a read-only Eventhouse that includes a KQL database is created. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Workspace admins can turn on monitoring for their workspaces' under Audit and usage settings Choose the Checkbox according to the suggested recommended value.
