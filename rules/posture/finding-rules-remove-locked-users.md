# Remove locked users

ID: posture/finding-rules-remove-locked-users
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting removes the user after the automatic team removal of locked users, making team governance easier. Recommended Value: Should be in range of [ 1 ] to [ 30 ]

## Response

Remediation Instructions: Log into the application. Navigate to and click on 'Admin & Settings' from the left panel. Click on the 'User Locking Policy' from the extended left panel. Enable the toggle button of 'Enable user locking policy'. Enable the toggle button of 'Remove locked users'. Select the suggested value from 'Remove users if the number of days after locking is more than' in the drop-down. Click the 'Save' button.
