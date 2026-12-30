# Enable Login / API Allowlist

ID: posture/finding-rules-enable-login-api-allowlist
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If enabled, access to Sumo Logic is granted only to IPs/CIDRs added to the allowlist. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Service allowlist' settings tab. Enter the IP Address and CIDR under the 'IP Address or CIDR' text box. Click on 'Add' button. Select the suggested value for the 'Enable Login / API Allowlist' checkbox.
