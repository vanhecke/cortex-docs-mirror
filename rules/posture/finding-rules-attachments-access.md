# Attachments Access

ID: posture/finding-rules-attachments-access
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting sets the role required to download event attachments, such as native crash reports or log files. Recommended Value: Should be one of these values: [ owner ], [ manager ], [ admin ]

## Response

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'General settings' under the organization. Select the suggested value of 'Attachments Access' from the dropdown.
