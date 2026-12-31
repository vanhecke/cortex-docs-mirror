# Password restore
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: YOUTRACK_INSTANCE
FID: 160002926
FType: Password restore is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-restore

## Description

This setting allows sending an email message with a link to restore their password to users who request a password reset. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' icon in the top right corner. Click on 'Access Management'. Click on 'Auth modules'. Select and click on the 'Hub' link from Auth modules list. Toggle the 'Password restore' to the suggested value.
