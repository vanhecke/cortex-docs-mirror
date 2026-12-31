# Define workspace retention period
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003068
FType: Define workspace retention period is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/define-workspace-retention-period

## Description

Turn off this setting to accept the minimum retention period of 7 days. After 7 days the workspace and items in it will be permanently deleted. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Define workspace retention period' under Workspace settings Toggle to the suggested recommended value for 'Define workspace retention period'
