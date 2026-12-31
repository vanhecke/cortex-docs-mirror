# SMS Passcodes
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000847
FType: SMS Passcodes is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sms-passcodes

## Description

Codes sent via text; vulnerable to SIM swapping and interception, so disabled for better security. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Navigate to Users > Administrators > Administrator Login Settings. Locate SMS Passcodes and ensure it is unchecked/disabled. Click Save.
