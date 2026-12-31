# Enforce SSO login
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: EXPIRATION_REMINDER_ORGANIZATION
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-sso-login

## Description

This setting allows enforcement of SSO so that all organization members must authenticate via an identity provider(IDP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Your Account' from the top right side. Click on 'Gear' Icon. Navigate to the 'Single Sign-On' under the 'Security' section from the left menu. Enter mandatory details. Enable the toggle button of 'Enable for Users'. Toggle the 'Enforce SSO login' to the suggested value. Click on the 'update' button.
