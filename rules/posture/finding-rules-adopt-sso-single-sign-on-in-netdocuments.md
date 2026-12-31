# Adopt SSO (Single sign on) in netDocuments
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/adopt-sso-single-sign-on-in-netdocuments

## Description

Implement Single Sign-On (SSO) in netDocuments for unified and secure access with a single login. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the upper-right corner, select your name > Admin > repository name. In the Navigation Pane, select Security Center > Advanced Authentication. The Advanced Authentication Configuration page has a section titled Federated Identity. Choose the type of federated identity server you will use and configure it. Note: In order to comply with this control, at least 80% of the users must be using SSO.
