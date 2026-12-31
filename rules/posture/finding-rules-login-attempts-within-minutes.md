# Login Attempts - Within Minutes
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: AUTOMOX_ORGANIZATION
FID: 160002982
FType: Login Attempts - Within Minutes is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/login-attempts-within-minutes

## Description

Tme frame in minutes. If the user exceeds the allowed number of login attempts during this time frame, the account is locked. Recommended Value: At most [ 90 ]

## Remediation

Remediation Instructions: Login to 'Automox' application Click on three dots menu on the top right corner Click on 'Security' Navigate to 'Login Attempts' and click on Update button Select recommended option for setting for 'Login Attempts - Within Minutes'
