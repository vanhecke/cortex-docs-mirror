# UID/GID Management
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION
FID: 160002699
FType: UID/GID Management is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/uid-gid-management

## Description

A User ID (UID) is a unique value assigned by a Unix operating device to each user. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to 'UID/GID Management' section. Update the 'Enable UID/GID management for users' checkbox as the recommended value. Click 'Save' button.
