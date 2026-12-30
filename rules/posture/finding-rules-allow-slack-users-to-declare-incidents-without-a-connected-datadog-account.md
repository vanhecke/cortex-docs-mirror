# Allow Slack users to declare incidents without a connected Datadog account

ID: posture/finding-rules-allow-slack-users-to-declare-incidents-without-a-connected-datadog-account
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Anyone in your Slack workspace can run /datadog incident to declare incidents even if they haven’t connected their account; unconnected users are assigned a generic “Slack app user” as incident commander. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Go to Incidents > Settings. Enable Slack if not enabled. Toggle to enable Allow Slack users to declare incidents without a connected Datadog account. Additionally you can check box Include Slack workspace guests. Save.
