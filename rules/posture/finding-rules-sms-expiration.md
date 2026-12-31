# SMS expiration
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000803
FType: SMS expiration is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sms-expiration

## Description

For additional security, SMS passcodes can be set to expire after a set time with the "SMS expiration" setting. Recommended Value: Should be in range of [ 1 ] to [ 10 ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal. Click on Settings. Click on SMS Passcodes. Go to SMS Expiration. Expire SMS passcodes after a set time SMS passcodes expire 10 minutes after issuance.
