# Hardware Tokens
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000846
FType: Hardware Tokens is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/hardware-tokens

## Description

Physical device-based MFA; strong security but disabled here, removing this physical factor. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Navigate to Users > Administrators > Administrator Login Settings. Find the Hardware Tokens option. Ensure the checkbox or toggle for Hardware Tokens is disabled. Click Save.
