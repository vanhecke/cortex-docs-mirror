# Require MFA
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SEGMENT_ORGANIZATION
FID: 160002793
FType: MFA is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-mfa

## Description

Multi-factor Authentication (MFA) provides an additional layer of security when logging into a Segment account. When MFA is enabled, users must enter their username and password, and a one-time use code. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login into the Segment Application. Click on the 'Setting icon' at the bottom left corner. Click on 'Authentication'. Navigate to the 'Advanced Settings' tab. Enable the toggle button of 'Require MFA'. Click on the 'Save Changes' button.
