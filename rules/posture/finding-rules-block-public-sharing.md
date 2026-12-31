# Block public sharing
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CLICKUP_ACCOUNT
FID: 160002592
FType: Allow admins to manage private Spaces is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-public-sharing

## Description

This setting enables and restricts users from publicly sharing list views, board views, docs, and task views. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile icon' at the bottom left corner. Click on any workspace. Click on the 'Settings' option. Click on the 'Security & Permissions' option from the left panel. Navigate to the 'Advanced permissions' section. Select the suggested value for the 'Block public sharing' toggle button.
