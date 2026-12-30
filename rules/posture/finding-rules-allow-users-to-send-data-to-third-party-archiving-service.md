# Allow users to send data to third-party archiving service

ID: posture/finding-rules-allow-users-to-send-data-to-third-party-archiving-service
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allow users to send data to third-party archiving service. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under the "Storage" section, find "Send data to third-party archiving service". Toggle the setting to ON (blue). Select your third-party provider from the dropdown list. Zoom integrates with specific archiving partners like Global Relay and Smarsh. Enter the required configuration settings provided by your chosen archiving service. This usually includes information like an SMTP delivery address, username, and potentially other credentials.
