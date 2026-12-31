# Enable for institutionally owned computers
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000011
FType: For institutionally owned computers is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-for-institutionally-owned-computers

## Description

Allow Macs that are owned by your organization (not personal/BYOD) to be enrolled through User-Initiated Enrollment. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'Computers' tab go to "Enable for institutionally owned computers". Choose the recommended value for this setting. [Disable]
