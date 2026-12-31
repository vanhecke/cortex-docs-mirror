# Email Domain Allowlist
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000133
FType: Email Domain Allowlist is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/email-domain-allowlist

## Description

Indicates whether the Email Domain Allowlist is visible (true) or hidden (false) in Setup. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. Set the switch next to 'Email Domain Allowlist' to the suggested value.
