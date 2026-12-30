# Identity - Guest user access restrictions

ID: posture/finding-rules-identity-guest-user-access-restrictions
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Setting this option to Guest users have the same access as members grants all member user permissions to guest users by default. Recommended Value: Should be equal to [ Guest user access is restricted to properties and memberships of their own directory objects (most restrictive) ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Users->User Settings from left panel. Navigate to Guest user access. Select the radio "Guest user access is restricted to properties and memberships of their own directory objects (most restrictive)" against "Guest user access restrictions". Click on "Save".
