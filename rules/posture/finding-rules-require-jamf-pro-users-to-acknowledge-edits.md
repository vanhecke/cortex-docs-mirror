# Require Jamf Pro users to acknowledge edits
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000002
FType: Jamf Pro users to acknowledge edits is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-jamf-pro-users-to-acknowledge-edits

## Description

Jamf Pro users will be prompted to type COMMIT in the criteria summary before saving. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Impact alert notifications and go to "Scopeable objects". Find a checkbox which says "Require Jamf Pro users to acknowledge edits". Choose the recommended value for this setting. [Enable]
