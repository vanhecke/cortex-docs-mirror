# Restrict content with protected labels from being shared via link with everyone in your organization
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003143
FType: Content with protected labels from being shared via link with everyone in your organization is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-content-with-protected-labels-from-being-shared-via-link-with-everyone-in-your-organization

## Description

This setting will prevent content with protection settings in the sensitivity label from being shared via link with everyone in your organization. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Restrict content with protected labels from being shared via link with everyone in your organization' under Information protection Toggle to the suggested recommended value.
