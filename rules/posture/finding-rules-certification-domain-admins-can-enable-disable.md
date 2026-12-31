# Certification - Domain admins can enable/disable
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003168
FType: Certification - Domain admins can enable/disable is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/certification-domain-admins-can-enable-disable

## Description

Select the admins who can view and change this setting, including any security group selections you've made.. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal. Choose the Tenant settings tab. Click on the 'Certification' under 'Export and sharing settings' tab. Toggle the 'Domain admins can enable/disable' as per the suggested value.
