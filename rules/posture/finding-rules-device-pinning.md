# Device pinning
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000725
FType: Device pinning is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/device-pinning

## Description

This setting allows user to be exempt from the maximum number of devices synchronized with Box account. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'User Settings' under the navigation tab. Navigate to the 'New User default Settings' section. Select the suggested value for 'Exempt users from maximum allowed devices' checkbox. Click on the 'Save' button.
