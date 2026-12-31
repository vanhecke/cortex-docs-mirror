# Operating systems Allow Blackberry devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000822
FType: Operating systems Allow Blackberry devices is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/operating-systems-allow-blackberry-devices

## Description

Legacy support for BlackBerry OS devices. Rarely used now but still configurable. Helps organizations block outdated platforms. Can aid compliance in regulated industries. Recommended Value: Should be a substring of [ blackberry ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow BlackBerry Devices to permit authentication from BlackBerry smartphones. Decide whether to encourage updates or block outdated versions (if applicable), though support for BlackBerry is limited and mostly legacy.
