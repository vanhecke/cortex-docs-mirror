# SAML/WS-Fed identity providers
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001310
FType: SAML/WS-Fed identity providers is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/saml-ws-fed-identity-providers

## Description

This setting allows enforcement of SAML/WS-Fed so that all organization members must authenticate via an identity provider (IdP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Microsoft Entra ID' under 'Azure Services'. Click on 'External Identities' from left menu. Click on 'All Identity provider' from left menu. Click on 'New SAML/WS-Fed IdP' link. Enter all mandatory details for SAML/WS-Fed IdP. Click on save button.
