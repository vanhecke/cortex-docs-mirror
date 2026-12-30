# Prevent toll bypass and send calls through the PSTN

ID: posture/finding-rules-prevent-toll-bypass-and-send-calls-through-the-pstn
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Turn on this setting to send calls through the PSTN and incur charges rather than sending them through the network and bypassing the tolls. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Voice' from left panel. Click on 'Calling policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Prevent toll bypass and send calls through the PSTN' to suggested value. Click on 'Save' button.
