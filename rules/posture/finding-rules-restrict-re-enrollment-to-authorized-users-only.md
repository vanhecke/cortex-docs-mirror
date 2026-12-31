# Restrict re-enrollment to authorized users only
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000008
FType: Re-enrollment to authorized users only is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-re-enrollment-to-authorized-users-only

## Description

Only allow re-enrollment of mobile devices and computers if the user has the applicable privilege (“Mobile Devices” or “Computers”) or their username matches the Username field in User and Location information. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'General' tab go to "Restrict re-enrollment to authorized users only". Choose the recommended value for this setting. [Enable]
