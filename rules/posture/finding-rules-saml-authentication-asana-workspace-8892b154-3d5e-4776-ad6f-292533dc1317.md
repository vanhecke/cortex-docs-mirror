# SAML authentication
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE
FID: 160000655
FType: SAML authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/saml-authentication-asana-workspace-8892b154-3d5e-4776-ad6f-292533dc1317

## Description

Set up Asana with custom SSO solution for added security. Recommended Value: Should be equal to [ Required ]

## Remediation

Remediation Instructions: Login to 'Asana' application. Click on dropdown near 'profile' icon. Click on 'Admin console'. From Left menu navigate to 'Security'. Click on 'SAML Authentication'. Select custom SSO solution setting.
