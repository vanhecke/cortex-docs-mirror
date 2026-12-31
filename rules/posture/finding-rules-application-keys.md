# Application keys
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000226
FType: Application keys is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/application-keys

## Description

The Application Keys tab in Personal Settings allows you to manage your application keys. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Navigate to APM. Select sensitive-data-scanner. Click on Organization settings and change it to Personal settings. Under the Security section click on Application Keys. On the Right lick on New Key and enter the Name of the Key. Click on Create Key. You can Edit the scope by clicking on the Key and click Edit next to scope. Checkbox the Scopes and click save.
