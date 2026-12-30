# Require sign-in after the device has been inactive for (minutes)

ID: posture/finding-rules-require-sign-in-after-the-device-has-been-inactive-for-minutes
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting specifies the length of time that the mobile phone can be inactive before the password is required to reactivate it. Recommended Value: At most [ 30 ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Require sign-in after the device has been inactive for (minutes)'. Click on 'Save'.
