# Enable maximum expiration period for public links
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002568
FType: Maximum expiration period for public links is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-maximum-expiration-period-for-public-links

## Description

If this setting is enabled, 'Expires at' will be mandatory for public links. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Enable maximum expiration period for public links' section. Toggle the 'Enable maximum expiration period for public links' to the suggested value.
