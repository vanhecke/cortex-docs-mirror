# Inbound access settings - B2B Collaboartion - External users and groups - Applies to

ID: posture/finding-rules-inbound-access-settings-b2b-collaboartion-external-users-and-groups-applies-to
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

B2B collaboration inbound access settings lets you collaborate with people outside of your organization by allowing them to sign in using their own identities. These users become guests in your Microsoft Entra tenant. You can invite external users directly or you can set up self-service sign-up so they can request access to your resources. Recommended Value: Should be equal to [ AllUsers ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->External Identities ->Cross-tenant access settings from left panel. Navigate to Default settings. Click on "Edit inbound defaults" under Inbound access settings. Navigate to B2B collaboration -> External users and groups. Select "All external users and groups" under Applies to. Click on "Save".
