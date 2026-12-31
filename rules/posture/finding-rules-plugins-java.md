# Plugins Java
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000832
FType: Plugins Java is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/plugins-java

## Description

Similar to Flash; detects Java plugins which may be security risks. Can be configured to warn or block based on presence. Recommended Value: Should be equal to [ Block all versions ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Plugins section. For Java, enable the setting to warn users immediately if their Java plugin is out of date. Configure the policy to block users if their Java plugin is more than 14 days (2 weeks) out of date for enhanced security. Alternatively, if Java is not essential, block all versions to eliminate risks entirely.
