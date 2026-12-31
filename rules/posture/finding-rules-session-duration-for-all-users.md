# Session Duration for All Users
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000719
FType: Session Duration for All Users is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/session-duration-for-all-users

## Description

This setting sets a limit on how long a managed user can stay logged into their account without activity. Recommended Value: Should be one of these values: [ 10 minutes ], [ 15 minutes ], [ 30 minutes ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Security' under the navigation tab. Navigate to the 'Uploads' section. Select the suggested value for 'Session Duration for All Users'. Click on the 'Save' button.
