# Web App Session Timeout
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCUSIGN_ORGANIZATION
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/web-app-session-timeout

## Description

This setting specifies a timeout duration in minutes to prevent an account session from remaining active indefinitely. This timeout setting includes web browser and mobile web browser sessions. Recommended Value: At most [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Enter the suggested value in 'Web App Session timeout(minutes)' text box. Click on the 'Save' button.
