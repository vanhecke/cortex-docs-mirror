# Blocklist
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002258
FType: Blocklist is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/blocklist

## Description

Blocks listed email addresses/domains from submitting tickets. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in as admin. Go to Admin Center → People → Configuration → Settings. Enter emails/domains in Blocklist. Save changes.
