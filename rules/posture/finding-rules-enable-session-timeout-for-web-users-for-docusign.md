# Enable session timeout for web users for Docusign
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-session-timeout-for-web-users-for-docusign

## Description

Configure session timeouts for Docusign users to automatically log them out after a period of inactivity, enhancing security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In DocuSign dashboard - Go to Account > Security setting in the side panel. Set "Web App Session Timeout (minutes)" up to 120 minutes. Set "Mobile App Session Timeout (minutes)" up to 120 minutes. Suppress In Session Certificate Enforcement" option must be set to false.
