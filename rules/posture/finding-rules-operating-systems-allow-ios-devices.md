# Operating systems Allow iOS devices

ID: posture/finding-rules-operating-systems-allow-ios-devices
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Permits access from iPhones and iPads. Common in BYOD environments. Can be combined with policies like screen lock and biometric enforcement. Recommended Value: Should be equal to [ If older than the latest version ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow iOS Devices to permit authentication from all iOS devices. Under Encourage users to update, choose Immediately to prompt users when their iOS version becomes out of date or reaches end-of-life. Under Block versions, select Immediately to block authentication from unsupported or outdated iOS versions.
