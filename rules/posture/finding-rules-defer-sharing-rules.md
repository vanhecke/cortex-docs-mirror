# Defer Sharing Rules
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000155
FType: Defer Sharing Rules is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/defer-sharing-rules

## Description

Indicates whether sharing rule calculations are suspended (true) or not (false). Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. In the 'Deferred Sharing Calculations' section, set the suggested value for the 'Defer Sharing Rule Calculations' check box. Click 'save' at the bottom of the page.
