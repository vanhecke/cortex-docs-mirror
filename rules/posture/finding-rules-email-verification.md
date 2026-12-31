# Email Verification
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: YOUTRACK_INSTANCE
FID: 160002932
FType: Email Verification is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/email-verification

## Description

This setting determines whether users must verify their email addresses to log in to YouTrack. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' icon in the top right corner. Click on 'Access Management'. Click on 'Auth modules'. Click on the 'Common Settings' link from the right. Navigate to the 'Settings' tab. Toggle 'Email Verification' to the suggested value. Click on the 'Save' button.
