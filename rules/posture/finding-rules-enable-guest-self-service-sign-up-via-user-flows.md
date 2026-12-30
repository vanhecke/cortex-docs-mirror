# Enable guest self-service sign up via user flows

ID: posture/finding-rules-enable-guest-self-service-sign-up-via-user-flows
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Yes means that you can enable self-service sign up for guests via user flows associated with applications in your directory. No means that applications cannot be enabled for self-service sign up by guests and require them to be invited to your directory. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Users->User Settings from left panel. Navigate to External users. Navigate to Guest invite settings. Click on "No" under "Enable guest self-service sign up via user flows". Click on "Save".
