# Make private calls

ID: posture/finding-rules-make-private-calls
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting controls all calling capabilities in Teams. Turn off this setting to turn off all calling functionality in Teams. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Voice' from left panel. Click on 'Calling policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Make private calls' to suggested value. Click on 'Save' button.
