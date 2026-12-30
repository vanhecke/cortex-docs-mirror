# Number of sign in failures before device is wiped

ID: posture/finding-rules-number-of-sign-in-failures-before-device-is-wiped
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting specifies the number of attempts a user can make to enter the correct password for the mobile device. You can enter any number from 4 through 16. Recommended Value: At most [ 10 ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Number of sign in failures before device is wiped'. Click on 'Save'.
