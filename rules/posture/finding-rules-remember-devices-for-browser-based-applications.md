# Remember devices for browser-based applications
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000819
FType: Remember devices for browser-based applications is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/remember-devices-for-browser-based-applications

## Description

Allows users to skip 2FA on trusted browsers for a set period (e.g., 7 days). Reduces friction for frequent users. Devices must pass health checks first. Not recommended for shared or public computers. Recommended Value: Should be equal to [ Remember devices for browser-based applications with risk-based protection ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to Remembered Devices. Enable Remember devices for browser-based applications. Select Remember devices with risk-based protection for 30 days. Under Add Trusted Networks, specify the public IP addresses or ranges.
