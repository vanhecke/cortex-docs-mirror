# Authentication policy

ID: posture/finding-rules-authentication-policy-cisco-duo-instance-408f728d-ba71-45f1-9172-fc88e230b55a
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Defines global rules for login authentication. It can enforce 2FA or allow passwordless login where supported. Also helps set fallback or backup methods. Central to securing access across all apps. Recommended Value: Should be equal to [ Enforce MFA ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. (This step applies to both existing and new policies.). Navigate to the Authentication policy. Select Enforce MFA to enforce device or user enrollment before granting access.
