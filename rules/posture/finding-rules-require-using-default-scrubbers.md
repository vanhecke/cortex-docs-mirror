# Require Using Default Scrubbers
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003049
FType: Using Default Scrubbers is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-using-default-scrubbers

## Description

This setting prevents things like passwords and credit cards from being stored for all projects. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'Security & Privacy' under the organization. Navigate 'Require Using Default Scrubbers' under DATA SCRUBBING. Toggle 'Require Using Default Scrubbers' button to the suggested value.
