# Organization level: Require complex board password - Upper and lowercase letters
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001286
FType: Require complex board password - Upper and lowercase letters is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-require-complex-board-password-upper-and-lowercase-letters

## Description

require that passwords be complex and specify which requirements passwords must meet. These can include: Upper case and Lower case are required. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Sharing' section under Security settings. Scroll down to the 'Content' section. Toggle the 'Allow public sharing' option to enable it. Check the option 'Upper and lower case letters' as per the suggested value.
