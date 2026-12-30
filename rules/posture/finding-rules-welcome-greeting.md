# Welcome greeting

ID: posture/finding-rules-welcome-greeting
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When this setting is turned On, authorized users can update the welcome greeting for a call queue. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Voice application policies". Click on "Global (Org-wide default)" policy. Scroll to "Call queues" section and click to expand. Use the toggle "Welcome greeting" to select the recommended value. Click on "Save".
