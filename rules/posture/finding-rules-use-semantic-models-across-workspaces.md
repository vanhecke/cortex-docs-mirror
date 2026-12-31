# Use semantic models across workspaces
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003067
FType: Use semantic models across workspaces is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/use-semantic-models-across-workspaces

## Description

Users in the organization can use semantic models across workspaces if they have the required Build permission. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Use semantic models across workspaces' under Help ans Support. Toggle to the suggested recommended value for 'Use semantic models across workspaces'
