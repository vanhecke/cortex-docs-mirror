# Enforce Authentication Requirements on Sender when Signing

ID: posture/finding-rules-enforce-authentication-requirements-on-sender-when-signing
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When the sender is also a recipient on an envelope, this setting requires any authentication requirements set on the envelope to be met for the user to view and sign. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Select the suggested value for the 'Enforce authentication requirements on sender when signing' under 'Authentication Settings'. Click on the 'Save' button.
