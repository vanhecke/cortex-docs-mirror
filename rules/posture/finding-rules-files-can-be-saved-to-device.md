# Files can be saved to device
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000728
FType: Files can be saved to device is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/files-can-be-saved-to-device

## Description

This setting prevents users from saving files for offline use when restricted. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Mobile' under the navigation tab. Navigate to the 'User Permissions for Box Mobile Application' section. Toggle the 'Files Can be Saved to Device' to the suggested value. Click on the 'Save' button.
