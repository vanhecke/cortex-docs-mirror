# Require Authentication for Request and Upload APIs
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002256
FType: Authentication for Request and Upload APIs is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-authentication-for-request-and-upload-apis

## Description

Ensures only authenticated users submit tickets via APIs and forms. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in as admin. Go to Admin Center → People → Configuration → Settings. Enable 'Require authentication for request/uploads APIs'. Save changes.
