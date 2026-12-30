# Zoom's live transcription feature

ID: posture/finding-rules-zoom-s-live-transcription-feature
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Whether to enable Zoom's live transcription feature. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the setting "Closed captioning". Toggle "Closed captioning" to ON (blue). This is a prerequisite for live transcription. Check the box for "Enable live transcription service to show transcript on the side panel in-meeting". This specifically enables Zoom's built-in live transcription feature.
