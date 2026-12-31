# Require sign-in after the device has been inactive for (minutes)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001390
FType: Sign-in after the device has been inactive for (minutes) is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-sign-in-after-the-device-has-been-inactive-for-minutes

## Description

This setting specifies the length of time that the mobile phone can be inactive before the password is required to reactivate it. Recommended Value: At most [ 30 ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Require sign-in after the device has been inactive for (minutes)'. Click on 'Save'.
