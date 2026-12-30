# Remember devices for browser-based applications

ID: posture/finding-rules-remember-devices-for-browser-based-applications
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allows users to skip 2FA on trusted browsers for a set period (e.g., 7 days). Reduces friction for frequent users. Devices must pass health checks first. Not recommended for shared or public computers. Recommended Value: Should be equal to [ Remember devices for browser-based applications with risk-based protection ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to Remembered Devices. Enable Remember devices for browser-based applications. Select Remember devices with risk-based protection for 30 days. Under Add Trusted Networks, specify the public IP addresses or ranges.
