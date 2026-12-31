# SSO
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sso

## Description

Single sign-on (or SSO) allows you to manage your organization’s entire membership via a third-party provider. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'Auth' under the organization. Select Provider and Get started with Single sign on.
