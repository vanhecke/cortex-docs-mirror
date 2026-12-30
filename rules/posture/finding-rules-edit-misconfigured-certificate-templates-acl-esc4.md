# Edit misconfigured certificate templates ACL (ESC4)

ID: posture/finding-rules-edit-misconfigured-certificate-templates-acl-esc4
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Edit misconfigured certificate templates ACL (ESC4) to control which users or groups can enroll for certificates based on specific templates, preventing unauthorized certificate issuance or misuse. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Identify the vulnerable certificate template, and remove overly permissive modifications permissions (e.g. WriteProperty), which allows any user to change the settings of that certificate template.
