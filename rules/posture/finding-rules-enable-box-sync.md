# Enable Box Sync
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000724
FType: Box Sync is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-box-sync

## Description

This setting allow users to synchronize files between Box and desktop. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'User Settings' under the navigation tab. Navigate to the 'New User default Settings' section. Select the suggested value for 'Allow users to synchronize files between Box and their desktop' checkbox. Click on the 'Save' button.
