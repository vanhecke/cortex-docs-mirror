# Authentication Policy

ID: posture/finding-rules-authentication-policy-ping-identity-instance-7687a9a9-0dda-4f8f-b5c6-9381a40d68f2
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allows enforcement of SSO so that all organization members must authenticate via an identity provider(IDP). Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on 'PingIdentity' from the left navigate panel. Select Environments. Click on the 'Experiences' icon from the left side panel. Click on 'Authentication'. Navigate to the 'Authentication Policies' tab. Click on the 'Add Policy' icon from the right side. Select the value 'External Identity Provider' from the 'STEP TYPE' dropdown. Enter the mandatory details. Click on the 'Save' button.
