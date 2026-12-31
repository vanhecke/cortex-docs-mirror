# Redaction
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002249
FType: Redaction is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/redaction

## Description

Automatically removes credit card numbers from incoming tickets. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Account → Security → More. Scroll to the Redaction section. Enable the checkbox for “Automatically redact credit card numbers. Save changes to activate automatic redaction for all incoming ticket content.
