# User Activity Logging
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002205
FType: User Activity Logging is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-activity-logging

## Description

You can enable Workday to log user activity and create a logging record. You can use the View User Activity report to view user activity in Workday over a selected time period. Alternatively, you can use the User Activity data source to create a custom report that includes specific fields you want to monitor. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit tenant setup - system. Go to "User Activity Logging" select the suitable option Click on "OK" button at the bottom
