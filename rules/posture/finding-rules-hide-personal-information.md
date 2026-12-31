# Hide Personal Information
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000130
FType: Hide Personal Information is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/hide-personal-information

## Description

Note, for new organization this value setting will not be visible. Indicates if personal information fields in user records are hidden from external users (true) or not (false). Salesforce recommends that you enable Enhanced Conceal Personal Info instead of Hide Personal Information. To do that this field must be set to false. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. Set the switch next to 'Hide Personal Information' to the suggested value.
