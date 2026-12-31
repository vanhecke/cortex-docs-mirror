# Operating systems Allow Android devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000821
FType: Operating systems Allow Android devices is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/operating-systems-allow-android-devices

## Description

Grants or blocks access to Android-based smartphones or tablets. Can be part of a mobile access control policy. Often used to restrict untrusted or non-compliant OSes. Recommended Value: Should be equal to [ End of life ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow Android Devices to permit authentication from Android smartphones and tablets. Under Encourage users to update, choose Immediately to prompt users to update when their OS version is out of date or reaches end-of-life (EOL). Under Block versions, select Immediately to block authentication from devices running outdated or unsupported Android versions.
