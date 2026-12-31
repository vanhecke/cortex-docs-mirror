# Send Email via Gmail
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002261
FType: Send Email via Gmail is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/send-email-via-gmail

## Description

Allows Zendesk to send outbound emails through Gmail servers for authenticated addresses. Misconfiguration may lead to delivery issues or abuse. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to Zendesk Admin Center. In the left sidebar, click Channels. Select Email from the dropdown. Scroll to 'Send email via Gmail'. If you do not rely on Gmail routing, disable the checkbox. If enabled, monitor for Gmail/Zendesk rate limits.
