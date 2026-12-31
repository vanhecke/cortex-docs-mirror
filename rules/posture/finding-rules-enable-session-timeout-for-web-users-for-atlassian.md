# Enable session timeout for web users for Atlassian
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-session-timeout-for-web-users-for-atlassian

## Description

Configure session timeouts for web users to automatically log them out after a period of inactivity, reducing the risk of unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To select an idle session duration from an authentication policy: Go to admin.atlassian.com. Select your organization if you have more than one. Select Security > Authentication policies. Select Edit for the policy you want to modify. On the Settings page, select length of time for Idle session duration. The value should be equal to or lower than 2 hours.
