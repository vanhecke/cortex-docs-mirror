# Save To device only if encrypted
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000744
FType: Save To device only if encrypted is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/save-to-device-only-if-encrypted

## Description

This setting allows a file to be saved to device only if it is encrypted. This applies to Android devices only. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Mobile' under the navigation tab. Navigate to the 'User Permissions for Box Mobile Application' section. Toggle the 'Save To Device Only If Encrypted' to the suggested value. Click on the 'Save' button.
