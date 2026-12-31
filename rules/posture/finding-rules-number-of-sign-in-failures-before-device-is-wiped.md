# Number of sign in failures before device is wiped
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001389
FType: Number of sign in failures before device is wiped is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/number-of-sign-in-failures-before-device-is-wiped

## Description

This setting specifies the number of attempts a user can make to enter the correct password for the mobile device. You can enter any number from 4 through 16. Recommended Value: At most [ 10 ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Number of sign in failures before device is wiped'. Click on 'Save'.
