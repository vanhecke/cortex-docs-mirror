# Immutable External Groups (Public Preview)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATABRICKS_ACCOUNT
FID: 160000881
FType: Immutable External Groups (Public Preview) is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/immutable-external-groups-public-preview

## Description

Prevents UI-based edits to SCIM-provisioned external groups to preserve IdP-managed access control. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to Databricks Administration. Open Admin Console. Navigate to Previews in the sidebar. Enable Immutable External Groups.
