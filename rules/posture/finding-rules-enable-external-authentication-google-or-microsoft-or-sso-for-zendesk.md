# Enable external Authentication (google or microsoft or SSO) for Zendesk
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000439
FType: External authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-external-authentication-google-or-microsoft-or-sso-for-zendesk

## Description

Enable external authentication (e.g., Google, Microsoft, SSO) for Zendesk to streamline and secure user login processes. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To enable Zendesk authentication Open Admin Center, click Account in the sidebar, then select Security > Team member authentication. Make sure External authentication is selected. follow the authentication steps. Click Save.
