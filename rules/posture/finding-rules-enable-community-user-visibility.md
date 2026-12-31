# Enable Community User Visibility
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000149
FType: Community User Visibility is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-community-user-visibility

## Description

Indicates whether site users in the same site can see each other regardless of the organization-wide defaults (true) or not (false). This setting does not apply to guest users. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. Click edit at the top of the page. In the 'User Visibility Settings' section set the suggested value for the 'Site User Visibility' check box. Click 'save' at the bottom of the table.
