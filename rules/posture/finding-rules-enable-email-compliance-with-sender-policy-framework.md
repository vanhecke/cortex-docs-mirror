# Enable email compliance with Sender Policy Framework
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000138
FType: Email compliance with Sender Policy Framework is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-email-compliance-with-sender-policy-framework

## Description

Indicates whether outgoing emails comply with Sender Policy Framework (SPF) email authentication (true) or not (false). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Deliverability' in the quick find box. Set the suggested value for the 'Enable compliance with standard email security mechanisms' check box. Click 'save' at the top of the page.
