# Custom Terms of Service
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001957
FType: Custom Terms of Service is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/custom-terms-of-service

## Description

Set custom terms of service that members and guests will have to accept before using Slack. If you already have a URL for your custom terms of service, you can enter that instead. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From your desktop, click your organization name in the sidebar. Hover over Tools & settings, then click Organization settings. Click Settings on the left, then select Organization settings. Click Enable next to Custom terms of service. Enter your Terms of service. Note that there is a limit of 16,000 characters. Choose whether guests will use the same TOS as members or create one specifically for them. Click Next. Decide whether existing members and guests will be required to accept your custom terms the next time they sign in to Slack. Click Enable custom terms of service to finish.
