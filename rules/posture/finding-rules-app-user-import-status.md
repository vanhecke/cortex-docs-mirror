# App user import status

ID: posture/finding-rules-app-user-import-status
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

In Okta, the "App user import status" notification is typically part of the global notifications feature; this can be enabled to alert administrators or users when an app user import process completes or encounters issues. These notifications are useful for tracking the status of bulk imports of users into applications within Okta. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to the Okta Admin Console with the Admin account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit" and then go to the Global notifications. Checkbox app user import status. Click Save.
