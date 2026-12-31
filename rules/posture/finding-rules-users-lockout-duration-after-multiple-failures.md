# Users lockout duration after multiple failures
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002081
FType: Users lockout duration after multiple failures is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-lockout-duration-after-multiple-failures

## Description

The amount of time in minutes a user will be locked out of their account after entering the set number of incorrect passwords. Recommended Value: At least [ 60 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Password Policy' tab. Select the suggested values for the 'Lockout Duration In Minutes' dropdown under 'User locked out after'. Click on the 'Update' button.
