# Authenticate users with a Google account(Enabled by Default)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000232
FType: Authenticate users with a Google account(Enabled by Default) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/authenticate-users-with-a-google-account-enabled-by-default

## Description

Authenticate users with a Google account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to Login Methods. Go to Google (Enabled by Default ) and select On from the dropdown.
