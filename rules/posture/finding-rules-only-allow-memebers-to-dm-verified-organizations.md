# Only allow Memebers to DM verified Organizations

ID: posture/finding-rules-only-allow-memebers-to-dm-verified-organizations
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When disabled, members can only accept invitations from verified organizations. Invitations can always be sent to any organization. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From your desktop, click your workspace name in the sidebar. Select Tools & settings from the menu, then click Organization settings. Click Slack Connect in the left sidebar, then select Settings. Click on Direct messages, go to 'Let members accept DM invitations from unverified organizations'. Uncheck the toggle next to Enable. Click Save Setting.
