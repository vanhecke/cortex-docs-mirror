# Session Timeout
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: YOUTRACK_INSTANCE
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/session-timeout-youtrack-instance-4880765b-f635-4361-9983-45453a1e54a7

## Description

This setting allows to specify the duration for a session can remain idle before YouTrack terminates it automatically. Recommended Value: Should be one of these values: [ 10 minutes ], [ 30 minutes ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' icon in the top right corner. Click on 'Access Management'. Click on 'Auth modules'. Click on the 'Common Settings' link from the right. Navigate to the 'Settings' tab. Select the suggested value for the 'Session Timeout' dropdown. Click on the 'Save' button.
