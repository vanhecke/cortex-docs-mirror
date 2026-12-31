# Define workspace retention period - Number of days
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003069
FType: Define workspace retention period - Number of days is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/define-workspace-retention-period-number-of-days

## Description

Enter the number of days to retain a workspace before it's permanently deleted. My Workspace workspaces will be retained for 30 days automatically. Other workspaces can be retained for up to 90 days. Recommended Value: Should be in range of [ 7 ] to [ 90 ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Define workspace retention period' under Workspace settings After Enabling the settings, Enter the recommened Number of days
