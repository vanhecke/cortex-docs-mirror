# Inbound calls can be routed to call groups

ID: posture/finding-rules-inbound-calls-can-be-routed-to-call-groups
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting controls whether incoming calls can be forwarded to a call group. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Calling policies". Click on "Global (Org-wide default)" policy. Toggle the "Inbound calls can be routed to call groups" to recommended value. Click on "Save".
