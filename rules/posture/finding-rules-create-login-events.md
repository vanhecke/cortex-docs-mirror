# Create login events
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000031
FType: Create login events is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/create-login-events

## Description

Create events that trigger each time a user logs in. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Computer management option and go to "Check in " tab. Choose the recommended value for the setting "Create login events". [Enable]
