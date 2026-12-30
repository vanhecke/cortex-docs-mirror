# Do not send email confirmation upon email address change

ID: posture/finding-rules-do-not-send-email-confirmation-upon-email-address-change
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

if enabled, the email address will be changed immediately, without confirmation by the user. The user would only receive an email informing them that the change of their email address has been performed. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Do not send email confirmation upon email address change' section. Toggle the 'Do not send email confirmation upon email address change' to the suggested value.
