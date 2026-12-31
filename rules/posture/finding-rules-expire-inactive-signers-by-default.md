# Expire Inactive Signers by Default
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCHUB_ORGANIZATION
FID: 160002615
FType: Expire Inactive Signers by Default is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/expire-inactive-signers-by-default

## Description

Signer expirations can be turned on or off on a per-sign-request basis before sending each request. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select your organization under 'ORGANIZATIONS' section from left panel. Click on 'Settings' from the left panel. Click on 'Sign Requests' from the left menu. Navigate to the 'Expiration'. Select the suggested value against the 'Expire inactive signers by default'. Click the 'Save' button.
