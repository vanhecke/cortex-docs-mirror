# FTPS Access

ID: posture/finding-rules-ftps-access
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting uses FTP with SSL/TLS encryption for an extra layer of security. If FTPS is enabled but regular FTP Access is disabled, the user can ensure that transfers over FTP will always be encrypted. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Advanced Preferences' option from the extended left panel. Click on 'Enable ShareFile Tools'. Navigate to 'External Tools'. Select the suggested value for the 'FTPS Access' checkbox. Click on the 'Submit Changes' button.
