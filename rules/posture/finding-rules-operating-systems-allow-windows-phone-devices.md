# Operating systems Allow Windows Phone devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000828
FType: Operating systems Allow Windows Phone devices is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/operating-systems-allow-windows-phone-devices

## Description

Allows access from legacy Windows Phone OS. Rarely used; typically blocked. Important to restrict due to lack of updates. Recommended Value: Should be a substring of [ windowsphone ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow Windows Phone Devices to permit authentication from Windows Phone devices. Note: This policy is enabled based on company needs. Since Windows Phone is largely deprecated, access should be carefully monitored and limited to supported devices only.
