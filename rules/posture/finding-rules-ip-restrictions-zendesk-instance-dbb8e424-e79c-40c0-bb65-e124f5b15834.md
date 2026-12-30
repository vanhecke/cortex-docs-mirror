# IP Restrictions

ID: posture/finding-rules-ip-restrictions-zendesk-instance-dbb8e424-e79c-40c0-bb65-e124f5b15834
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Restricts agent access to specific trusted IP addresses. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Account → Security → Advanced → IP Restrictions. Enable IP restriction by checking 'Only allow listed IP addresses'. Add trusted office and VPN IP ranges to the whitelist. Save the configuration and test access from allowed networks.
