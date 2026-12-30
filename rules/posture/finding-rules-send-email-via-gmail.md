# Send Email via Gmail

ID: posture/finding-rules-send-email-via-gmail
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allows Zendesk to send outbound emails through Gmail servers for authenticated addresses. Misconfiguration may lead to delivery issues or abuse. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to Zendesk Admin Center. In the left sidebar, click Channels. Select Email from the dropdown. Scroll to 'Send email via Gmail'. If you do not rely on Gmail routing, disable the checkbox. If enabled, monitor for Gmail/Zendesk rate limits.
