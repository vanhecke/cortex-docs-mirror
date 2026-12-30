# Translate messages

ID: posture/finding-rules-translate-messages
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Turn on this setting to let users automatically translate Teams messages into the language specified by their personal language settings for Microsoft 365 or Office 365. Read more on inline message translation in Microsoft Teams. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Messaging" tab in the left panel by clicking on it. Click and navigate to "Messaging policies". Click on "Global (Org-wide default)" policy. Toggle the switch "Translate messages" to select the recommended value. Click on "Save".
