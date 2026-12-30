# Operating systems Allow Other OS devices

ID: posture/finding-rules-operating-systems-allow-other-os-devices
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls access for devices running unidentified or uncommon OS types. Helps prevent access from unknown or risky platforms. Often blocked by default. Recommended Value: Should be a substring of [ unknownos ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Locate Allow Other OS Devices and disable this option to block authentication from unrecognized or unsupported operating systems.
