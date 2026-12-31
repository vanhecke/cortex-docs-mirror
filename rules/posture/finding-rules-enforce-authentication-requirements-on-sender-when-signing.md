# Enforce Authentication Requirements on Sender when Signing
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCUSIGN_ORGANIZATION
FID: 160000888
FType: Authentication Requirements on Sender when Signing is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-authentication-requirements-on-sender-when-signing

## Description

When the sender is also a recipient on an envelope, this setting requires any authentication requirements set on the envelope to be met for the user to view and sign. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Select the suggested value for the 'Enforce authentication requirements on sender when signing' under 'Authentication Settings'. Click on the 'Save' button.
