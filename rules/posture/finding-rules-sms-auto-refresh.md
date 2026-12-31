# SMS auto refresh
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000804
FType: SMS auto refresh is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sms-auto-refresh

## Description

For additional security, SMS passcodes auto refersh will be send automatically "SMS auto refresh" setting. Recommended Value: Should be equal to [ Don’t automatically refresh SMS passcodes ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal. Click on Settings. Click on SMS Passcodes. Go to SMS Auto-Refresh. Select Don't automatically refresh SMS passcodes.
