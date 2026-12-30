# Operating systems Allow Android devices

ID: posture/finding-rules-operating-systems-allow-android-devices
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Grants or blocks access to Android-based smartphones or tablets. Can be part of a mobile access control policy. Often used to restrict untrusted or non-compliant OSes. Recommended Value: Should be equal to [ End of life ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow Android Devices to permit authentication from Android smartphones and tablets. Under Encourage users to update, choose Immediately to prompt users to update when their OS version is out of date or reaches end-of-life (EOL). Under Block versions, select Immediately to block authentication from devices running outdated or unsupported Android versions.
