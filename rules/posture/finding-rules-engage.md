# Engage
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000003
FType: Engage monitoring is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/engage

## Description

Allows the interface to display product announcements, tool tips, and alerts for outages and product issues. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the System option and go to "Engage" tab. Choose the recommended value for this setting. [Enabled by default and should always be enabled]
