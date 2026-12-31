# Intelligent Correlation
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000219
FType: Intelligent Correlation is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/intelligent-correlation

## Description

Intelligent Correlation uses a Machine Learning modeling approach. It automatically correlates Datadog Monitor events on your behalf, using underlying telemetry gathered within Datadog, and other heuristics. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Go to Event Management. Navigate to the Correlation Settings page. Select Correlation under Events section. Click on Enable.
