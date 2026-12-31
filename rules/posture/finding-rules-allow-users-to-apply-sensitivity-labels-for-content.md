# Allow users to apply sensitivity labels for content
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003141
FType: Allow users to apply sensitivity labels for content is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-apply-sensitivity-labels-for-content

## Description

With this setting enabled, Microsoft Purview Information Protection sensitivity labels published to users by your organization can be applied. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Allow users to apply sensitivity labels for content' under Information protection Toggle to the suggested recommended value for 'Allow users to apply sensitivity labels for content'
