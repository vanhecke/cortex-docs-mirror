# Organization level: Allow editing on embedded boards
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001269
FType: Allow editing on embedded boards is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-allow-editing-on-embedded-boards

## Description

To enable anyone to edit an embedded board, tick Also allow editing. No sign-in required. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Sharing' section under Security settings. Scroll down to the 'Content' section. Toggle the 'Allow sharing via embed' option to enable it. Uncheck the 'Allow editing on embedded board' as per the suggested value.
