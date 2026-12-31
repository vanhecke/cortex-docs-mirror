# Session Duration
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001931
FType: Session Duration is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/session-duration

## Description

Session duration is limits how long organization members can stay signed in to Slack on their desktop before they are required to sign in again. Recommended Value: Should be equal to [ 12 Hours ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on 'Security settings'. Navigate to the 'Sign in Settings' section. Click on 'Edit' button next 'Session Duration'. Select the checkbox for 'Sign users out on desktop'. Select the suggested value from options displayed for 'Session Duration'. Select the 'Hours' option from units drop-down. Click on the 'Save' button.
