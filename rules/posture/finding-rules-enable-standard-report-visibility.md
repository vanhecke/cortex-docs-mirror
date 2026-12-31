# Enable Standard Report Visibility
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000151
FType: Standard Report Visibility is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-standard-report-visibility

## Description

Indicates whether users can view reports based on standard report types that may expose data of users to whom they don't have access (true) or not (false). Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. Click edit at the top of the page. In the 'Other Settings' section set the suggested value for the 'Standard Report Visibility' check box. Click 'save' at the bottom of the table.
