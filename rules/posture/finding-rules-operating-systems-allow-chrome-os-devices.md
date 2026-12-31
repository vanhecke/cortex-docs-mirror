# Operating systems Allow Chrome OS devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000823
FType: Operating systems Allow Chrome OS devices is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/operating-systems-allow-chrome-os-devices

## Description

Enables Duo authentication on Chromebooks. Useful for schools or businesses using Google Workspace. Ensures that Chrome OS devices are covered by access policies. Recommended Value: Should be equal to [ If older than the latest version ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow Chrome OS Devices to allow authentication from Chrome OS systems. Under Encourage users to update, choose Immediately to prompt users when their OS becomes out of date or reaches end-of-life. Under Block versions, select Immediately to block authentication from unsupported Chrome OS versions.
