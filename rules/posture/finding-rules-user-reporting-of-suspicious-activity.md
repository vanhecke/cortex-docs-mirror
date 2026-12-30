# User reporting of suspicious activity

ID: posture/finding-rules-user-reporting-of-suspicious-activity
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If you disable the "Report suspicious activity via email" option, the "Report Suspicious Activity" button is removed from the email templates that use it. When you enable the "Report suspicious activity via email" option, events reported when users click the "Report Suspicious Activity" button appear on the Admin Console. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Okta Admin Console using the Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit" and then go to Global notifications. Checkbox: User report of suspicious activity. Click "Save".
