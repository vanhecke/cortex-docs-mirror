# Allow simple passwords

ID: posture/finding-rules-allow-simple-passwords
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting enables or disables the ability to use a simple password such as 1111 or 1234. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Allow simple passwords'. Click on 'Save'.
