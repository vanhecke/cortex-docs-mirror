# Operating systems Allow Windows Phone devices

ID: posture/finding-rules-operating-systems-allow-windows-phone-devices
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allows access from legacy Windows Phone OS. Rarely used; typically blocked. Important to restrict due to lack of updates. Recommended Value: Should be a substring of [ windowsphone ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow Windows Phone Devices to permit authentication from Windows Phone devices. Note: This policy is enabled based on company needs. Since Windows Phone is largely deprecated, access should be carefully monitored and limited to supported devices only.
