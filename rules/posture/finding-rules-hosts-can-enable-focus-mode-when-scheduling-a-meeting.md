# Hosts can enable Focus Mode when scheduling a meeting

ID: posture/finding-rules-hosts-can-enable-focus-mode-when-scheduling-a-meeting
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Whether the host can enable Focus Mode when scheduling a meeting. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the "Focus Mode" setting. Toggle "Focus Mode" to ON (blue). This enables the feature in general. Check the box next to "Allow host to enable focus mode when scheduling". This is the key setting that lets hosts schedule meetings with Focus Mode starting automatically.
