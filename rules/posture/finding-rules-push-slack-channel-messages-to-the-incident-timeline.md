# Push Slack channel messages to the incident timeline.

ID: posture/finding-rules-push-slack-channel-messages-to-the-incident-timeline
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This allows Datadog to ingest Slack conversations into the incident timeline to generate summaries and postmortems. Note: Bits AI’s incident management features can only be activated for one Datadog organization within a single Slack workspace. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Go to Incidents > Settings. Go to General Incidents > Integrations. Under Slack toggle Push Slack channel messages to the incident timeline to enable.
