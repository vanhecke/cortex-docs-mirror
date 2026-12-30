# Client Shares

ID: posture/finding-rules-client-shares
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

All clients who have download access to a particular folder have a Send button that allows them to send any files in the folder to a third-party recipient. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Advanced Preferences' option from the extended left panel. Click on 'Permissions'. Navigate to 'Client Shares'. Select the suggested value for 'Allow clients to share files'. Click on 'Save' button.
