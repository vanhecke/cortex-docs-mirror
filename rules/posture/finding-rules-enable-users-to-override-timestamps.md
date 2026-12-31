# Enable users to override timestamps
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000206
FType: Users to override timestamps is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-users-to-override-timestamps

## Description

Allow users to override the detection, declaration, and resolution timestamps of an incident. If an override is set, the new timestamp applies in incident search and analytics. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to Incidents > Settings. Go to General Incidents > Information. Toggle Override Status Timestamps to enable or disable.
