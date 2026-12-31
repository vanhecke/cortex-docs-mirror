# Notifications from Case Management
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000225
FType: Notifications from Case Management is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/notifications-from-case-management

## Description

Supports declaring incidents from cases, and notifying Slack/email channels about case-to-incident escalations. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to APM. Select sensitive-data-scanner. Click on Organization settings and change it to Personal settings. Click on Preferences, scroll to the bottom. In the Email me the following Notifications section click on the check box to enable the option.
