# Wipe Files on User Devices when User Accounts are Deleted
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002829
FType: Wipe Files on User Devices when User Accounts are Deleted is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/wipe-files-on-user-devices-when-user-accounts-are-deleted

## Description

This setting allows enforcement of the action of deleting all files and folders when a user account is deleted. Recommended Value: Should be equal to [ When a user account is deleted, perform a remote wipe on all devices connected to the user account ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Security' section under policies. Click on the 'Remote Wipe' to expand. Navigate to the 'Wipe Files on User Devices when User Accounts are Deleted'. Select the suggested value from the options listed. Click on the 'Save' button.
