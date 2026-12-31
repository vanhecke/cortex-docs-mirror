# Users locked out after failed login attempts
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002080
FType: Users locked out after failed login attempts is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-locked-out-after-failed-login-attempts

## Description

How many failed login attempts a user can make before they are locked out. Recommended Value: At most [ 6 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Password Policy' tab. Select the suggested values for the 'Failed Login Attempts' dropdown under 'User locked out after'. Click on the 'Update' button.
