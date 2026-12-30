# Request encryption on device

ID: posture/finding-rules-request-encryption-on-device
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting specifies whether device encryption is required. If set to $true, the mobile device must be able to support and implement encryption to synchronize with the server. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Request encryption on device'. Click on 'Save'.
