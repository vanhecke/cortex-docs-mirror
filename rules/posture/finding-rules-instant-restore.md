# Instant Restore

ID: posture/finding-rules-instant-restore
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Instant Restore enables account recovery of "Duo-Protected" accounts (accounts used to approve logins for Duo-protected applications and services) and "Duo Admin" administrator login accounts when a Duo Mobile user gets a new iOS or Android device. Recommended Value: Should be equal to [ Do not allow Instant Restore for Duo Mobile on Android and iOS ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on the Settings tab in the navigation menu. Select Duo Mobile App from the settings options. Navigate to the Instant Restore section. Select Do not allow Instant Restore for Duo Mobile on Android and iOS.
