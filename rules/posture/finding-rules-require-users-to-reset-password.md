# Require users to reset password
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000713
FType: Users to reset password is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-users-to-reset-password

## Description

The setting enforces users to reset their passwords after a defined amount of days. Recommended Value: Should be equal to [ 30 days ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Security' under the navigation tab. Navigate to the 'Password requirements' section. Enable the 'Require users to reset passwords every' checkbox. Select the suggested value from dropdown. Click on the 'Save' button.
