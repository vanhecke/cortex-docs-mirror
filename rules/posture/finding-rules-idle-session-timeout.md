# Idle Session Timeout
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_ONE_ORGANIZATION
FID: 160002646
FType: Idle Session Timeout is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idle-session-timeout

## Description

Users will automatically be signed out if they stay inactive over the chosen period. Recommended Value: Should be equal to [ 30 minutes ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of the 'Configure Settings' in the upper right corner. Click on 'Security' from the extended left panel. Click on 'Getting started' under the 'Security Policies' tab. Click on 'Default Policy' & the side dashboard will open. Click on the 'Advanced Settings' tab. Navigate to the 'Idle Session Timeout' section. Select the suggested value for the 'Idle Session Timeout' dropdown.
