# Group sync for specific user group and missing group for generic OIDC IdP

ID: posture/finding-rules-group-sync-for-specific-user-group-and-missing-group-for-generic-oidc-idp
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

OpenID Connect Identity Providers now support full group sync and adding a user to a group that they do not already belong to. This allows administrators to specify certain groups that users should be added to when their user identity is imported from an external IDP. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future Early Access features. You'll receive an email when your organization is auto-enrolled in an EA feature or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations and do not immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to Group Sync for specific user group and Missing Group for generic OIDC IdP to enable.
