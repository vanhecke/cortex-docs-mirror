# Email
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000797
FType: Email is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/email

## Description

Duo can notify users about changes to their account, such as when authentication devices are added or removed. Duo can also email administrators when users or admins report fraudulent activity or when users get locked out due to failed login attempts. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal. Click on Settings. Click on Notifications. Click on Email. Select send an email when a device is added, removed, password is changed, or a bypass code is generated.
