# Organization level: Require complex board password - password length
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001284
FType: Require complex board password - password length is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-require-complex-board-password-password-length

## Description

require that passwords be complex and specify which requirements passwords must meet. These can include: Minimum password length (from 6-14 characters; default is 8). Recommended Value: At least [ 8 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Sharing' section under Security settings. Scroll down to the 'Content' section. Toggle the 'Allow public sharing' option to enable it. Set the password legnth as per the suggested value.
