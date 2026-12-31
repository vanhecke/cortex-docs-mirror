# Throttling by login
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: YOUTRACK_INSTANCE
FID: 160002933
FType: Throttling by login is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/throttling-by-login

## Description

This setting allows the application of rate limits for logins and requests to verify credentials. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' icon in the top right corner. Click on 'Access Management'. Click on 'Auth modules'. Click on 'Common Settings'. Navigate to the 'Throttling' tab. Toggle 'Throttling by login' to the suggested value. Click on 'Save' button.
