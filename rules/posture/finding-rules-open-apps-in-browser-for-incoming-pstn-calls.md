# Open apps in browser for incoming PSTN calls

ID: posture/finding-rules-open-apps-in-browser-for-incoming-pstn-calls
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting controls whether apps are automatically opened in the browser for incoming PSTN calls to your users. This setting can be used to pass the phone of an inbound caller to an app to find the associated customer record while the call is taking place. Recommended Value: Should be equal to [ Disabled ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Calling policies". Click on "Global (Org-wide default)" policy. Toggle the "Open apps in browser for incoming PSTN calls" to recommended value. Click on "Save".
