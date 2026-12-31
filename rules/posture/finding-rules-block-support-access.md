# Block Support Access
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 160001303
FType: Support Access is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-support-access

## Description

This will block MongoDB Support from accessing Atlas infrastructure for any cluster in this organization without the admin's explicit permission. This setting lets users grant MongoDB Support defined hour(24) bypass at the Atlas cluster level to resolve support issues. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Click on the 'Organization Settings' option from the bottom of the left side panel. Toggle the 'Block MongoDB Support Access to Atlas Infrastructure' to the suggested value.
