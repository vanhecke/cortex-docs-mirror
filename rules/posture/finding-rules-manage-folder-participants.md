# Manage Folder Participants
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002838
FType: Manage Folder Participants is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/manage-folder-participants

## Description

Allow choosing whether resharing of new shared folders is enabled or disabled by default. Recommended Value: Should be equal to [ Allow external users to manage participants ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Security' section under policies. Click on 'Folder Sharing' to expand. Navigate to the 'Manage Folder Participants'. Select the suggested value for the 'Manage Folder Participants' checkbox. Enable the 'Allow external users to manage participants' checkbox. Click on the 'Save' button.
