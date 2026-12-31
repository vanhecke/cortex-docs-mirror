# Session duration for standard authentication
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE
FID: 160000656
FType: Session duration for standard authentication is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/session-duration-for-standard-authentication

## Description

These settings control session duration for web and desktop users using standard authentication( SAML timeout setting overrides this setting ). Recommended Value: Should be equal to [ Log out after 14 days ]

## Remediation

Remediation Instructions: Login to 'Asana' application. Click on dropdown near 'profile' icon. Click on 'Admin console'. From Left menu navigate to 'Security'. Click on 'Session management'. Check for 'Session duration'.
