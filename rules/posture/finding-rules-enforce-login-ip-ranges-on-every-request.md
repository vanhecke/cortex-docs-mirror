# Enforce login IP ranges on every request

ID: posture/finding-rules-enforce-login-ip-ranges-on-every-request
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Restricts the IP addresses from which users can access Salesforce to only the IP addresses defined in Login IP Ranges. If this setting is enabled, login IP ranges are enforced on each page request, including requests from client applications. If this setting isn't enabled, login IP ranges are enforced only when a user logs in. This setting affects all user profiles that have login IP restrictions. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Session Settings' section set the suggested value for the 'Enforce login IP ranges on every request' check box. Click 'save' at the bottom of the page.
