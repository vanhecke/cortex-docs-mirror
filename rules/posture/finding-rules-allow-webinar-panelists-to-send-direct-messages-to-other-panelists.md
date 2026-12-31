# Allow webinar panelists to send direct messages to other panelists
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002413
FType: Allow webinar panelists to send direct messages to other panelists is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-webinar-panelists-to-send-direct-messages-to-other-panelists

## Description

Whether to allow webinar panelists to send direct messages to other panelists. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management, then Account Settings. Locate the "Chat" setting under "In Webinar". Make sure "Chat" is turned ON. In the "Panelists can chat with" dropdown, select "Hosts and all panelists".
