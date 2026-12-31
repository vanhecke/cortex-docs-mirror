# Identity Providers
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: PING_IDENTITY_INSTANCE
FID: 160000636
FType: Identity Providers is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-providers

## Description

Using an external identity provider allows linked users to authenticate using the credentials provided by the external identity provider. An external identity provider includes mapping PingOne user attributes to attributes from the identity provider. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'PingIdentity' from the left navigate panel. Select Environments. Click on the 'Connections' icon from the left side panel. Navigate to the 'Identity Providers' section. Click on the 'External IDPs' from the left panel. Click on the 'Add Provider' button. Select the identity providers from the listed options. Add the required details and save the changes.
