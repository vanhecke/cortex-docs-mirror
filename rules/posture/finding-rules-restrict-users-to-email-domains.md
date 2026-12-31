# Restrict users to email domains
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: HARNESS_ACCOUNT
FID: 160001230
FType: Users to email domains is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-users-to-email-domains

## Description

Using this setting, whitelisted domains can be used for login. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear' icon of the 'ACCOUNT SETTING' from the bottom left menu bar. Click on the 'Authentication' menu. Toggle the 'Restrict users to email domains' to the suggested value. Input the domain in the textbox of 'Allow login from these domains'. Click on the 'Save' button.
