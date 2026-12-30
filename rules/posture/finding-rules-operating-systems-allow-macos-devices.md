# Operating systems Allow macOS devices

ID: posture/finding-rules-operating-systems-allow-macos-devices
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Grants or blocks login from macOS devices. Widely used in enterprise and education. Can integrate with macOS login screen and Duo. Recommended Value: Should be equal to [ If older than the latest version ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow macOS Devices to permit authentication from all macOS devices. Enable Encourage users to update immediately when their macOS version becomes out of date or reaches end of life. Enable Block versions immediately to block access from unsupported or outdated macOS versions.
