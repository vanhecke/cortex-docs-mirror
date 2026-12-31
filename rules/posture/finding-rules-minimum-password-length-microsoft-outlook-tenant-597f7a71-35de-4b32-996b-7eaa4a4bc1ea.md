# Minimum password length
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001686
FType: Minimum Password Length is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-password-length-microsoft-outlook-tenant-597f7a71-35de-4b32-996b-7eaa4a4bc1ea

## Description

This setting specifies the minimum number of characters required in the mobile device password. Recommended Value: At least [ 11 ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Minimum password length'. Click on 'Save'.
