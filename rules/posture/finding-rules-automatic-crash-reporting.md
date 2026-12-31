# Automatic Crash Reporting
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002138
FType: Automatic Crash Reporting is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/automatic-crash-reporting

## Description

This setting will gather information on logs when a room device crashes and will be uploaded to Cisco to help improve the quality of the service. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Privacy' section. Toggle the 'Enable Automatic Crash reporting' to the suggested value.
