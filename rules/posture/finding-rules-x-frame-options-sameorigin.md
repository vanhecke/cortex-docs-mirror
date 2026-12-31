# X-Frame-Options: SAMEORIGIN
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001783
FType: SAMEORIGIN is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/x-frame-options-sameorigin

## Description

Sets the X-Frame-Options response header to SAMEORIGIN for all UI pages. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Enable this property to set the X-Frame-Options response header to SAMEORIGIN for all UI pages' check box. Click the 'Save' button at the bottom of the section.
