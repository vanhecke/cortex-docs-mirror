# Debug Files Access

ID: posture/finding-rules-debug-files-access
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting sets the role required to download debug information files, proguard mappings and source maps. Recommended Value: Should be one of these values: [ owner ], [ manager ], [ admin ]

## Response

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'General settings' under the organization. Select the suggested value of 'Debug Files Access' from the dropdown.
