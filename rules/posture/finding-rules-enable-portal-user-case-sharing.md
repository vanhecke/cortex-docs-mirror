# Enable Portal User Case Sharing
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000161
FType: Portal User Case Sharing is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-portal-user-case-sharing

## Description

Indicates whether portal users can access related contacts for cases that they own (true) or not (false). Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. Click 'save' at the bottom of the page.
