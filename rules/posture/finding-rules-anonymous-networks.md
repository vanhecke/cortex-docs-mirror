# Anonymous networks
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000833
FType: Anonymous networks is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/anonymous-networks

## Description

Detects access from Tor, VPNs, or anonymizers. Admins can warn, block, or challenge these sessions. Useful to prevent identity obfuscation. Recommended Value: Should be equal to [ Require MFA or passwordless authentication every time ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Anonymous Networks section. Select Require 2FA or passwordless authentication even if it would normally be skipped to enforce strong authentication. Save the changes to apply the policy.
