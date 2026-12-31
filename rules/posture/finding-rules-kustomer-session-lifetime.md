# Kustomer Session Lifetime
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: KUSTOMER_INSTANCE
FID: 160002722
FType: Kustomer Session Lifetime is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/kustomer-session-lifetime

## Description

This setting allows users to configure how long users stay authenticated within Kustomer before being required to log in again. This setting will work outside of how SSO may be configured. Recommended Value: Should be equal to [ 24 Hours ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' icon from the left panel. Navigate to 'Authentication' under 'SECURITY' in the extended left panel. Select the suggested numeric value and hour unit for 'Kustomer Session Lifetime' dropdown. Click on the 'Save Changes' button.
