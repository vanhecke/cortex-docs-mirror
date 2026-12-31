# Require identity verification for change of email address for Salesforce
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000395
FType: Identity verification for change of email address for Salesforce is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-identity-verification-for-change-of-email-address-for-salesforce

## Description

Mandate identity verification when users change their email address in Salesforce to prevent unauthorized changes. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Identity, and then click Identity Verification. Select Require identity verification for email address changes.
