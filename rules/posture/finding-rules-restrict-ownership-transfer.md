# Restrict Ownership Transfer
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000739
FType: Ownership Transfer is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-ownership-transfer

## Description

This setting allows users to restrict transfer ownership of a file or folder to external collaborators. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Content & Sharing' under the navigation tab. Navigate to the 'Collaborating on Content' section. Select the suggested value for 'Do not allow ownership of content to be transferred to external users' checkbox. Click on the 'Save' button.
