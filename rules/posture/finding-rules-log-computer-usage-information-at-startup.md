# Log Computer Usage information at startup
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000028
FType: Log Computer Usage information at startup is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/log-computer-usage-information-at-startup

## Description

Log the date/time of startup. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Computer management option and go to "Check in " tab. Choose the recommended value for the setting "Log Computer Usage information at startup" under 'Create startup script'. [Enable]
