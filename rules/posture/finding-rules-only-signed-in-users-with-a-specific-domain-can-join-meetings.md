# Only signed in users with a specific domain can join meetings

ID: posture/finding-rules-only-signed-in-users-with-a-specific-domain-can-join-meetings
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Only signed in users with a specific domain can join meetings. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Meeting tab). Under "Security", find "Only authenticated users can join meetings" and enable it. Next to the now enabled setting, you'll see an "Edit" button. Click it. Choose the option that allows specifying domains (it might be called "Zoom users with specified domains" or similar). Enter the allowed domain(s) (e.g., yourcompany.com). You can enter multiple domains separated by commas.
