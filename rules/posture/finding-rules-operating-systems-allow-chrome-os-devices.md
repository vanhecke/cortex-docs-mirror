# Operating systems Allow Chrome OS devices

ID: posture/finding-rules-operating-systems-allow-chrome-os-devices
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enables Duo authentication on Chromebooks. Useful for schools or businesses using Google Workspace. Ensures that Chrome OS devices are covered by access policies. Recommended Value: Should be equal to [ If older than the latest version ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow Chrome OS Devices to allow authentication from Chrome OS systems. Under Encourage users to update, choose Immediately to prompt users when their OS becomes out of date or reaches end-of-life. Under Block versions, select Immediately to block authentication from unsupported Chrome OS versions.
