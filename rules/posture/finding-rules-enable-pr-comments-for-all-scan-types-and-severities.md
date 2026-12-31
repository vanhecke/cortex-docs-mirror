# Enable PR comments for all scan types and severities
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000250
FType: PR comments for all scan types and severities is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-pr-comments-for-all-scan-types-and-severities

## Description

Enable this to apply PR comments across all types and severities. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to Security > Code Security > Settings. In Repository Settings, click Global PR Comment Configuration. Configure the settings: Enable PR comments for all scan types and severities: Enable this to apply PR comments across all types and severities. Enable for Static Analysis (SAST): Toggle this option to enable PR comments for SAST. If enabled, specify a minimum severity threshold. Additionally, select Exclude PR comments if violations are detected in test files to prevent comments on issues found in test files. Click Save.
