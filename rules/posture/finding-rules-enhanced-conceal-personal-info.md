# Enhanced Conceal Personal Info
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000131
FType: Enhanced Conceal Personal Info is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enhanced-conceal-personal-info

## Description

Indicates if personal information fields in user records are hidden from external users (true) or not (false). When this field is set to true, you can choose which fields are classified as personal information and hidden on the User Management Settings Setup page. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. Set the switch next to 'Enhanced Conceal Personal Info' to the suggested value.
