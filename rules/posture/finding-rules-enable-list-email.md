# Enable List Email

ID: posture/finding-rules-enable-list-email
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Indicates whether Salesforce logs sent list emails as activities. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: From Setup, enter Permission Sets in the Quick Find box, and select Permission Sets. Click one of the standard permission sets. Scroll to the Systems section and click System Permissions. On the System Permissions page, click Edit. Select Allow sending of List Emails, and click Save.
