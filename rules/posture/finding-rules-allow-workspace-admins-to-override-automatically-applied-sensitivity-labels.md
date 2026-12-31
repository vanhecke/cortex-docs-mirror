# Allow workspace admins to override automatically applied sensitivity labels
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003142
FType: Allow workspace admins to override automatically applied sensitivity labels is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-workspace-admins-to-override-automatically-applied-sensitivity-labels

## Description

With this setting enabled, workspace admins can change or remove sensitivity labels that were applied automatically by Fabric, for example, as a result of label inheritance. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Allow workspace admins to override automatically applied sensitivity labels' under Information protection Toggle to the suggested recommended value for 'Allow workspace admins to override automatically applied sensitivity labels'
