# Recipient Authentication Skip Option

ID: posture/finding-rules-recipient-authentication-skip-option
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting determines if recipients that have recently passed authentication can skip authentication. This setting only applies to Phone Authentication, SMS Authentication, and Knowledge-Based ID checks. Recommended Value: Should be equal to [ Recipients cannot skip authentication when accessing subsequent envelopes from the same sender ]

## Response

Remediation Instructions: Log into the application. Click on the 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Select the suggested value for the 'Recipient Authentication Skip Option' under 'Authentication Settings'. Click on the 'Save' button.
