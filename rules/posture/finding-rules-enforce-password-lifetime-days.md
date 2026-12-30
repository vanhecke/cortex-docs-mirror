# Enforce password lifetime (days)

ID: posture/finding-rules-enforce-password-lifetime-days
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting enables the administrator to configure a length of time after which a mobile device password must be changed. Recommended Value: At most [ 90 ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. From the left panel, under 'Mobile', select 'Mobile device mailbox policy'. Click on the policy name from the list of policies. On the 'Edit mobile device mailbox policy' panel, under the 'Security' select suggested value for 'Enforce password lifetime (days)'. Click on 'Save'.
