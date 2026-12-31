# Enable Manual User Record Sharing
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000160
FType: Manual User Record Sharing is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-manual-user-record-sharing

## Description

Indicates whether users can share their own user record (true) or not (false). Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. Click 'save' at the bottom of the page.
