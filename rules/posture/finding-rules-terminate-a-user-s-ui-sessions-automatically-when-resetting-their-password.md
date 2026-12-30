# Terminate a User’s UI Sessions Automatically When Resetting Their Password

ID: posture/finding-rules-terminate-a-user-s-ui-sessions-automatically-when-resetting-their-password
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Indicates what happens to a user's UI sessions when an admin resets that user's password. If true, all of the user's UI sessions are terminated. If false, no UI sessions are terminated. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. Set the suggested value for the 'Terminate all of a user’s sessions when an admin resets that user’s password' check box. Click 'save' at the bottom of the page.
