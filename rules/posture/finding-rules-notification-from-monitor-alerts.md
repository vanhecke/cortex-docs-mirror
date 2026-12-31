# Notification from monitor alerts
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000223
FType: Notification from monitor alerts is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/notification-from-monitor-alerts

## Description

Sends alerts from monitors into Slack channels (and optionally escalates to incidents); notifications can trigger incidents too. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to APM. Select sensitive-data-scanner. Click on Organization settings and change it to Personal settings. Click on Preferences, scroll to the bottom. In the Email me the following Notifications section click on the check box to enable the option.
