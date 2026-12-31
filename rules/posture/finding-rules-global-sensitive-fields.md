# Global Sensitive Fields
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003050
FType: Global Sensitive Fields is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/global-sensitive-fields

## Description

This setting allows additional field names to match against when scrubbing data for all projects. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'Security & Privacy' under the organization. Navigate to DATA SCRUBBING. Enter suggested value for 'Global Sensitive Fields'.
