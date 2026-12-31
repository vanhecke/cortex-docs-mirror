# Login Method using Password
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000200
FType: Login Method using Password is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/login-method-using-password

## Description

This setting enforces users to log in with email & password. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Profile Icon' from the bottom left corner. Click on the 'Organization Settings' sub-menu. Navigate to the 'SECURITY' section from the extended left panel. Click on the 'Login Methods' sub-menu. Configure the 'Login Methods' as per suggested value. Click on the 'Save' button on the pop-up to configure.
