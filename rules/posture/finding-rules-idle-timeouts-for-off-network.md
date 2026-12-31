# Idle Timeouts for Off network
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002130
FType: Idle Timeouts for Off network is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idle-timeouts-for-off-network

## Description

This setting will set the common idle session timeout to apply to all users in organization. Recommended Value: Should be equal to [ 30 Minutes ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Idle Timeouts' section. Enable the toggle button of 'Webex Web client idle Timeout'. Select the suggested value from the 'Off network' drop-down list.
