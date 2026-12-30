# Disconnects and reconnects: AD Agent

ID: posture/finding-rules-disconnects-and-reconnects-ad-agent
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Notifies administrators of any disruptions or reconnections between Okta and their active Directory (AD) agent. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Okta Admin Console with your Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit", then go to the Global notifications. Checkbox disconnects and reconnects: AD agent. Click "Save".
