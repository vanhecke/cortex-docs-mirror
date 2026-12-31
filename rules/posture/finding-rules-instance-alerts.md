# Instance Alerts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: NINTEX_TENANT
FID: 160002760
FType: Instance Alerts is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/instance-alerts

## Description

This setting lists alert notification settings and decides who gets notified when workflow instances fail. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' tab at the top right corner. Click on 'Alerts' from the left panel. Navigate to the 'Instance alerts' section. Select the suggested value for the 'Instance alerts' checkbox. Click on the 'Save' button.
