# Session Timeout

ID: posture/finding-rules-session-timeout-ringcentral-account-5a95e711-0aa3-4243-b43b-f42aa65877d6
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting is used to set the session timeout for all users on the account. When a user becomes inactive for a certain period of time, a warning message appears to notify the user that the session is about to expire. The user can click OK to keep the current session. If the user cannot click OK before the set time runs out, then the user will be logged out of the system and asked to log in once again. Recommended Value: Should be one of these values: [ 15 Minutes ], [ 30 Minutes ]

## Response

Remediation Instructions: Log into the application. Click on 'More' in the menu bar. Click on 'Security and Compliance'. Click on 'Session Timeout' under 'Security and Compliance'. Click on the dropdown list, then select the suggested value. Click on 'Save'.
