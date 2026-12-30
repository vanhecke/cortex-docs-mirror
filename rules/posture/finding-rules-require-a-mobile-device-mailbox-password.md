# Require a mobile device mailbox password

ID: posture/finding-rules-require-a-mobile-device-mailbox-password
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting specifies whether a password is required on the mobile device for Microsoft Exchange online. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Require a mobile device mailbox password'. Click on 'Save'.
