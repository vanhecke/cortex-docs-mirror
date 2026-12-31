# Dashboard Reports
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000240
FType: Dashboard Reports is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/dashboard-reports

## Description

Dashboard Reports allow users with the "Dashboard Reports Write" permission to schedule and send PDF reports to designated email or Slack recipients. This can be useful for sharing insights with people who may not have a Datadog account. For added control, use the Domain Allowlist to restrict which email domains are allowed to receive to dashboard reports. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to Organization settings. Click on Public Sharing. In the Settings Tab > Dashboard Reports > Enable. You will receive a prompt click enable.
