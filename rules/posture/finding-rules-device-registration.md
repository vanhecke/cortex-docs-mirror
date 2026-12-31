# Device registration
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000818
FType: Device registration is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/device-registration

## Description

Requires devices to be registered before accessing protected apps. Helps administrators track and control endpoint access. Often used alongside Trusted Endpoints. Enhances device management. Recommended Value: Should be equal to [ Block devices presenting currently registered device identifiers ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to Duo Desktop & device health. Navigate to Device Registration section. Enable Require devices to be registered using Duo Desktop, and then enable Block devices presenting already registered device identifiers.
