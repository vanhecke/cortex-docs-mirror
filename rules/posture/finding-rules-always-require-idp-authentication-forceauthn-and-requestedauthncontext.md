# Always Require IdP Authentication (ForceAuthn and RequestedAuthnContext)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002187
FType: Default Session Timeout Minutes is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/always-require-idp-authentication-forceauthn-and-requestedauthncontext

## Description

Select the check box and 1 of these options: ForceAuthn Only: Forces users to authenticate with their IdP, even if they still have a valid Single Sign-On session with their IdP. ForceAuthn and RequestedAuthnContext: Forces the user to authenticate with their IdP, and ensures that the RequestedAuthnContext element is honored. The RequestedAuthnContext element specifies the desired authentication methods. The forced authentication, therefore, will accept only the specified authentication methods when the SAML request is processed. Select this option if your IdP is ADFS 0. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Always Require IdP Authentication' checkbox. Select an option from the list under 'Always Require IdP Authentication'. Click on the 'OK' button at the bottom.
