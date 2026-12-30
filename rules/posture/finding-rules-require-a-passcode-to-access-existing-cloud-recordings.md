# Require a passcode to access existing cloud recordings

ID: posture/finding-rules-require-a-passcode-to-access-existing-cloud-recordings
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Require a passcode to access existing cloud recordings. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Recording tab). Find "Require passcode to access shared cloud recordings". This setting controls whether a passcode is required by default for cloud recordings. Check the box next to "Require passcode to access shared cloud recordings". Crucially, also check the box next to "Apply this setting to existing cloud recordings". This is the step that applies the passcode requirement to recordings that have already been created.
