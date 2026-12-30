# Number of security risk file types with Hybrid behavior

ID: posture/finding-rules-number-of-security-risk-file-types-with-hybrid-behavior
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

File handling options indicate what happens when users attempt to download specific file types either the file is download or executed in browser, the hyprid option allows both in different cases. Recommended Value: Should be equal to [ 0 ]

## Response

Remediation Instructions: From the Setup page search 'File Upload and Download Security' in the quick find box. Click edit at the top of the table. For any file type with an 'i' next to it, make sure it is set to download. Click 'save' at the bottom of the table.
