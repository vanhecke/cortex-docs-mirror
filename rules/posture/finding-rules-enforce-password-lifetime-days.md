# Enforce password lifetime (days)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001391
FType: Password lifetime (days) is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-password-lifetime-days

## Description

This setting enables the administrator to configure a length of time after which a mobile device password must be changed. Recommended Value: At most [ 90 ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Enforce password lifetime (days)'. Click on 'Save'.
