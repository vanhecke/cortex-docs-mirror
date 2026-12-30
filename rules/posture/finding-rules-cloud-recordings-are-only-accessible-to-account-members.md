# Cloud recordings are only accessible to account members

ID: posture/finding-rules-cloud-recordings-are-only-accessible-to-account-members
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Cloud recordings are only accessible to account members. People outside of your organization cannot open links that provide access to cloud recordings. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Go to Account Management > Account Settings. Click the Recording tab. "Only authenticated users can view cloud recordings" or similar: This is the setting you're describing. When enabled, only users who are logged into a Zoom account within your organization can access the recordings.
