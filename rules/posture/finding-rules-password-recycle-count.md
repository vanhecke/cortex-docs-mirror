# Password recycle count

ID: posture/finding-rules-password-recycle-count
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting specifies the number of past passwords that can be stored in a user's mailbox. A user can't reuse a stored password. Recommended Value: At least [ 10 ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Password recycle count'. Click on 'Save'.
