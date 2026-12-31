# Shared Dashboards
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000241
FType: Shared Dashboards is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/shared-dashboards

## Description

Allow users to share dashboards with viewers outside your Datadog organization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to Organization settings. Click on Public Sharing. In the Setting Tab. Click on Shared Dashboard > Enable.
