# Require Multi-Factor Authentication
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-multi-factor-authentication

## Description

For enhanced security, organization managers can enforce Multi-factor Authentication (MFA) for all users in the organization that log in with an email and password. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to Login Methods. Set the Require Multi-Factor Authentication setting to On or Off, according to your organization’s preference or policy requirements. Confirm your selection.
