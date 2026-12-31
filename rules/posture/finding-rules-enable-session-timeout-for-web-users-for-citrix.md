# Enable session timeout for web users for Citrix
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-session-timeout-for-web-users-for-citrix

## Description

Configure session timeouts for web users in Citrix to automatically log them out after a period of inactivity, reducing the risk of unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Login & Security Policy". In "Authentication" set "log inactive users out after" at least 1 hour.
