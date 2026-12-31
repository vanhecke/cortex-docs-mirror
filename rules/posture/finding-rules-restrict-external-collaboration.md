# Restrict external collaboration
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000726
FType: External collaboration is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-external-collaboration

## Description

This setting allows restricting the user from creating external collaborations for folders they own. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'User Settings' under the navigation tab. Navigate to the 'New User default Settings' section. Select the suggested value for 'Folders owned by managed users can only be collaborated within the organization checkbox. Click on the 'Save' button.
