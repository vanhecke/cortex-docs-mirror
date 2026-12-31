# Prevent Storing of IP Addresses
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003052
FType: Storing of IP Addresses is not prevented
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/prevent-storing-of-ip-addresses

## Description

This setting prevents IP addresses from being stored for new events on all projects. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'Security & Privacy' under the organization. Navigate 'Prevent Storing of IP Addresses' under DATA SCRUBBING. Toggle 'Prevent Storing of IP Addresses' button to the suggested value.
