# Enable Invite links
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000737
FType: Invite links is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-invite-links

## Description

This setting allows users to invite links grant collaborator access to a folder to people who click the link. If these links are disabled, users will still be able to invite collaborators through email invites sent securely by Box. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Content & Sharing' under the navigation tab. Navigate to the 'Collaborating on Content' section. Select the suggested value for 'Allow users to invite collaborators to folders using invite links' checkbox. Click on the 'Save' button.
