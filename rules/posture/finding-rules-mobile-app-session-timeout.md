# Mobile App Session Timeout
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCUSIGN_ORGANIZATION
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mobile-app-session-timeout

## Description

This setting specifies a timeout duration in minutes for account users who use a mobile device and the DocuSign mobile app to access the account. Recommended Value: At most [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Enter the suggested value in 'Mobile App Session Timeout (minute)' text box. Click on the 'Save' button.
