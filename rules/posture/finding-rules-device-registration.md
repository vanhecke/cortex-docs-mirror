# Device registration

ID: posture/finding-rules-device-registration
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Requires devices to be registered before accessing protected apps. Helps administrators track and control endpoint access. Often used alongside Trusted Endpoints. Enhances device management. Recommended Value: Should be equal to [ Block devices presenting currently registered device identifiers ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to Duo Desktop & device health. Navigate to Device Registration section. Enable Require devices to be registered using Duo Desktop, and then enable Block devices presenting already registered device identifiers.
