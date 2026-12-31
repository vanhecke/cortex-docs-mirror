# Enable Manager Groups
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000159
FType: Manager Groups is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-manager-groups

## Description

Indicates whether users can share records with their managers and manager subordinates groups (true) or not (false). Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. Click 'save' at the bottom of the page.
