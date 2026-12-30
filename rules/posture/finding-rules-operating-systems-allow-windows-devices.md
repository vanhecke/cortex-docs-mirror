# Operating systems Allow Windows devices

ID: posture/finding-rules-operating-systems-allow-windows-devices
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls access from Windows PCs and laptops. Can enforce Duo at Windows login. Essential for most enterprise environments. Recommended Value: Should be equal to [ Never ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow Windows Devices to permit authentication from Windows devices. Enable Encourage users to update immediately when their Windows version becomes out of date or reaches end of life. Enable Block versions immediately to block access from unsupported or outdated Windows versions.
