# Facebook Identity Provider
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: PING_IDENTITY_INSTANCE
FID: 160000637
FType: Facebook Identity Provider is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/facebook-identity-provider

## Description

Adding Facebook as an external identity provider (IdP) gives users the option to sign in with Facebook when accessing the application. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on 'PingIdentity' from the left navigation panel. Select Environments. Click on the 'Connections' icon from the left side panel. Navigate to the 'Identity Providers' section. Select the suggested value for the toggle button next to 'Facebook'. Click on the 'Disable' button from the confirmation pop-up.
