# Allow users to send data to third-party archiving service
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002344
FType: Allow users to send data to third-party archiving service is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-send-data-to-third-party-archiving-service

## Description

Allow users to send data to third-party archiving service. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under the "Storage" section, find "Send data to third-party archiving service". Toggle the setting to ON (blue). Select your third-party provider from the dropdown list. Zoom integrates with specific archiving partners like Global Relay and Smarsh. Enter the required configuration settings provided by your chosen archiving service. This usually includes information like an SMTP delivery address, username, and potentially other credentials.
