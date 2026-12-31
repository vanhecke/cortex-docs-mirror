# User location All other countries
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000816
FType: User location All other countries is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-location-all-other-countries

## Description

Uses geolocation to evaluate where a user is logging in from. Admins can allow, warn, or block access based on country or region. Helps prevent access from high-risk countries. Can be combined with risk-based policies. Recommended Value: Should be equal to [ Require MFA or passwordless authentication, even if it would normally be skipped ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. (This step applies to both existing and new policies.). Navigate to User Location. Navigate to section "All other countries". Select Require 2FA or passwordless authentication even if it would normally be skipped.
