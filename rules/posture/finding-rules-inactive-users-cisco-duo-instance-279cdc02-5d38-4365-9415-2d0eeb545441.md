# Inactive users

ID: posture/finding-rules-inactive-users-cisco-duo-instance-279cdc02-5d38-4365-9415-2d0eeb545441
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Duo is licensed on a per-user basis, you are charged based on the number of users you have in Duo, regardless of their activity. Send users to the trash after a set period of inactivity and enter the maximum number of days an inactive user will be permitted to remain in Duo (up to 365). The number of inactive days is calculated from the last successful Duo authentication. Failed authentication attempts do not reset the inactivity counter. Recommended Value: Should be in range of [ 15 ] to [ 30 ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on the Settings tab in the navigation menu. Select User Deletion from the settings options. Navigate to the Inactive Users section. Enable automatic user deletion by configuring the inactivity period. Set the number of days after which inactive users should be moved to the trash. Recommended setting: 30 days of inactivity, as per company policy. Save your changes to apply the updated settings.
