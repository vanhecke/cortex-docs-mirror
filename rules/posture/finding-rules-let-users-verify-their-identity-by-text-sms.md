# Let users verify their identity by text (SMS)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000106
FType: Let users verify their identity by text (SMS) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/let-users-verify-their-identity-by-text-sms

## Description

Let users verify their identity by text (SMS). Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Setup page search 'Identity Verification' in the quick find box and go to it. Set the suggested value for the 'Let users verify their identity by text (SMS)' check box. Note, if you are turning it off you will need to contact Salesforce directly to do so. Click 'save'.
