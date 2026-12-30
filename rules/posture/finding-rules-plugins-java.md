# Plugins Java

ID: posture/finding-rules-plugins-java
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Similar to Flash; detects Java plugins which may be security risks. Can be configured to warn or block based on presence. Recommended Value: Should be equal to [ Block all versions ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Plugins section. For Java, enable the setting to warn users immediately if their Java plugin is out of date. Configure the policy to block users if their Java plugin is more than 14 days (2 weeks) out of date for enhanced security. Alternatively, if Java is not essential, block all versions to eliminate risks entirely.
