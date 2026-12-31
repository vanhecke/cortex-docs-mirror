# Operating systems Allow Linux devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000825
FType: Operating systems Allow Linux devices is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/operating-systems-allow-linux-devices

## Description

Enables or blocks access from Linux desktops and servers. Useful for developers or IT teams. Can enforce SSH authentication with Duo. Recommended Value: Should be a substring of [ linux ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow Linux Devices to permit authentication from all Linux devices.
