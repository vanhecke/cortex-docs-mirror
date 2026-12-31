# 180 days before the MDM profile expires [ Devices]
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000007
FType: 180 days before the MDM profile expires [ Devices] is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/180-days-before-the-mdm-profile-expires-devices

## Description

This setting tells Jamf Pro to begin attempting to renew the MDM profile on managed mobile devices starting 181 days before it expires. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "MDM Profile settings" tab. Under 'MDM Profile Renewal for devices' go to "180 days before the MDM profile expires". Choose the recommended value for this setting. [Enable]
