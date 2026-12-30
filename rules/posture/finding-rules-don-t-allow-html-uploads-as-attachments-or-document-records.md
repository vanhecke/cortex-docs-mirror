# Don't allow HTML uploads as attachments or document records

ID: posture/finding-rules-don-t-allow-html-uploads-as-attachments-or-document-records
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prevent users from uploading files as attachments to records or as document records when the file types pose a security risk. Salesforce Files are not affected by this setting, even if their file types may pose a security risk. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'File Upload and Download Security' in the quick find box. Click edit at the top of the table. Set the suggested value for the 'Don't allow HTML uploads as attachments or document records' check box. Click 'save' at the bottom of the table.
