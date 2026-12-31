# Require a mobile device mailbox password
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001383
FType: Mobile device mailbox password is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-a-mobile-device-mailbox-password

## Description

This setting specifies whether a password is required on the mobile device for Microsoft Exchange online. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Require a mobile device mailbox password'. Click on 'Save'.
