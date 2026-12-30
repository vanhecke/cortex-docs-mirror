# Enforce password history

ID: posture/finding-rules-enforce-password-history
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Save users' previous passwords so that they must use a new, unique password when changing passwords. Password history is not saved until you set this value. The default is 3 passwords remembered. You cannot select No passwords remembered unless you select Never expires for the User passwords expire in field. This setting isn't available for Self-Service portals. Recommended Value: At least [ 3 ]

## Response

Remediation Instructions: From the Setup page search 'Password Policies' in the quick find box and go to it. Select the suggested value from the 'Enforce password history' drop down. Click 'save' at the bottom of the table.
