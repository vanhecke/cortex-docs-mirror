# Block meeting hosts from viewing their meeting cloud recordings

ID: posture/finding-rules-block-meeting-hosts-from-viewing-their-meeting-cloud-recordings
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If set to true, meeting hosts cannot view their meeting cloud recordings. Only the admins who have recording management privilege can access them. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Recording tab). Under "Cloud recording downloads," choose "Only authenticated users can view cloud recordings" (or similar wording). Enable "Require authentication to view cloud recordings". Optionally, add password protection, disable downloads, or restrict by email domain in the same section.
