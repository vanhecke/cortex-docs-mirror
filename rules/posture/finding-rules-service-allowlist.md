# Service Allowlist

ID: posture/finding-rules-service-allowlist
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Service Allowlist setting allows users to explicitly grant access to specific IP addresses and/or CIDR notations for logins, APIs, and dashboard access. Recommended Value: At least [ 1 ]

## Response

Remediation Instructions: Log into the application. Navigate to the 'Administration' option from the left panel. Navigate to on 'Account Security Settings'. Click on 'Service Allowlist Settings' tab. Select the suggested value for the 'Enable Login / API Allowlist' checkbox. Select the suggested value for the 'Enable Dashboard Allowlist' checkbox. Enter the suggested IP Address and CIDR under the 'IP Address or CIDR' text box. Provide a description under the 'Description' text box. Click on 'Add' button.
