# @mention email notification from event stream

ID: posture/finding-rules-mention-email-notification-from-event-stream
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sends email alerts when someone uses @email tags in event streams or incidents; allows directing notifications via email mentions. In both notification rules and individual monitors, you can use an @notification to add a team member, integration, workflow, or case to your notification. As you type, Datadog auto-recommends existing options in a drop-down menu. Click an option to add it to your notification. Alternatively, click @ Add Mention, Add Workflow, or Add Case. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Navigate to APM. Select sensitive-data-scanner. Click on Organization settings and change it to Personal settings. Click on Preferences, scroll to the bottom. In the Email me the following Notifications section click on the check box to enable the option.
