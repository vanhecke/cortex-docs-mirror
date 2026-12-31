# Enable 'Hide Option to Enable or Disable Updates'
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000484
FType: Hide Option to Enable or Disable Updates is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-hide-option-to-enable-or-disable-updates

## Description

Hide the option to enable or disable updates to enforce automatic updating. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Within Microsoft 365 security Go to Vulnerability management > Recommendations Read the relevant security recommendation and choose remediation or exception options.
