# Display criteria impact alert on Save for scopeable object edits
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000001
FType: Display criteria impact alert on Save for scopeable object edits is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/display-criteria-impact-alert-on-save-for-scopeable-object-edits

## Description

Jamf Pro users will be prompted with a deployment summary if edits are made to a scopeable object. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Impact alert notifications and go to "Scopeable objects". Find a checkbox which says "Display criteria impact alert on Save for scopeable object edits". Choose the recommended value for this setting. [Enable]
