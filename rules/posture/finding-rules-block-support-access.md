# Block Support Access

ID: posture/finding-rules-block-support-access
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This will block MongoDB Support from accessing Atlas infrastructure for any cluster in this organization without the admin's explicit permission. This setting lets users grant MongoDB Support defined hour(24) bypass at the Atlas cluster level to resolve support issues. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Click on the 'Organization Settings' option from the bottom of the left side panel. Toggle the 'Block MongoDB Support Access to Atlas Infrastructure' to the suggested value.
