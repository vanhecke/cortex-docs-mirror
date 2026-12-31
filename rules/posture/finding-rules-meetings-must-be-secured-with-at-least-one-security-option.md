# Meetings must be secured with at least one security option
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002460
FType: Meetings must be secured with at least one security option is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/meetings-must-be-secured-with-at-least-one-security-option

## Description

Whether all meetings must be secured with at least one security option. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Meeting tab. Under "Security", find "Require that all meetings are secured with at least one security option". Toggle this setting.
