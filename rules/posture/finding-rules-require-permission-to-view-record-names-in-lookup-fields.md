# Require permission to view record names in lookup fields.
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000150
FType: Permission to view record names in lookup fields. is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-permission-to-view-record-names-in-lookup-fields

## Description

Indicates whether users must have read access to a record to see the record's name in lookup and system fields (true) or not (false). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. Click edit at the top of the page. In the 'Other Settings' section set the suggested value for the 'Require permission to view record names in lookup fields' check box. Click 'save' at the bottom of the table.
