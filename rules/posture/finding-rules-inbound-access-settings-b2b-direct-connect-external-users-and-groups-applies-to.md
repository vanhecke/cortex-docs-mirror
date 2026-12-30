# Inbound access settings - B2B Direct Connect - External users and groups - Applies to

ID: posture/finding-rules-inbound-access-settings-b2b-direct-connect-external-users-and-groups-applies-to
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

B2B direct connect inbound access settings determine whether users from external Microsoft Entra tenants can access your resources without being added to your tenant as guests. By selecting "Allow access" below, you're permitting users and groups from other organizations to connect with you. To establish a connection, an admin from the other organization must also enable B2B direct connect. Recommended Value: Should be equal to [ AllUsers ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->External Identities ->Cross-tenant access settings from left panel. Navigate to Default settings. Click on "Edit inbound defaults" under Inbound access settings. Navigate to B2B direct connect -> External users and groups. Select "All external users and groups" under Applies to. Click on "Save".
