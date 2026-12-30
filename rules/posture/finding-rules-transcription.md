# Transcription

ID: posture/finding-rules-transcription
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls whether captions and transcription features are available during playback of meeting recordings. The person who started the recording needs this setting turned on for these features to work with their recording. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Voice' from left panel. Click on 'Calling policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'SIP devices can be used for calls' to suggested value. Click on 'Save' button.
