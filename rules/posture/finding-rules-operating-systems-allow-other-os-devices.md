# Operating systems Allow Other OS devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000829
FType: Operating systems Allow Other OS devices is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/operating-systems-allow-other-os-devices

## Description

Controls access for devices running unidentified or uncommon OS types. Helps prevent access from unknown or risky platforms. Often blocked by default. Recommended Value: Should be a substring of [ unknownos ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Locate Allow Other OS Devices and disable this option to block authentication from unrecognized or unsupported operating systems.
