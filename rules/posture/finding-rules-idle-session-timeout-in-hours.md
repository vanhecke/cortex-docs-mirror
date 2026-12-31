# Idle session timeout (In Hours)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: FIGMA_ORGANIZATION
FID: 160002646
FType: Idle Session Timeout is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idle-session-timeout-in-hours

## Description

Automatically log out accounts in organization if they're inactive for a certain time period. Recommended Value: At most [ 24 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the left sidebar. Select the 'Settings' tab. Navigate to 'Login and provisioning' Click on 'Idle session timeout'. Select setting as per suggested value. Click on 'Save' button.
