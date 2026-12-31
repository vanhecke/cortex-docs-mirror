# Operating systems Allow Windows devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000827
FType: Operating systems Allow Windows devices is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/operating-systems-allow-windows-devices

## Description

Controls access from Windows PCs and laptops. Can enforce Duo at Windows login. Essential for most enterprise environments. Recommended Value: Should be equal to [ Never ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow Windows Devices to permit authentication from Windows devices. Enable Encourage users to update immediately when their Windows version becomes out of date or reaches end of life. Enable Block versions immediately to block access from unsupported or outdated Windows versions.
