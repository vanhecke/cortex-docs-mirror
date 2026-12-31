# Allow JavaScript Source Fetching
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003045
FType: Allow JavaScript Source Fetching is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-javascript-source-fetching

## Description

This setting allows Sentry to scrape missing JavaScript source context when possible. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'Security & Privacy' under the organization. Navigate to 'Allow JavaScript Source Fetching' under Security & Privacy. Toggle 'Allow JavaScript Source Fetching' button to the suggested value. Click on Confirm.
