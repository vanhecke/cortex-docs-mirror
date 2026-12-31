# Debug Files Access
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003058
FType: Debug Files Access is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/debug-files-access

## Description

This setting sets the role required to download debug information files, proguard mappings and source maps. Recommended Value: Should be one of these values: [ owner ], [ manager ], [ admin ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'General settings' under the organization. Select the suggested value of 'Debug Files Access' from the dropdown.
