# Install template apps not listed in AppSource
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003160
FType: Install template apps not listed in AppSource is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/install-template-apps-not-listed-in-appsource

## Description

Users in the organization who have been granted permission to install template apps which were not published to Microsoft AppSource. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the Allow 'Install template apps not listed in AppSource' under Template App settings Choose the toogle button according to the suggested recommended value .
