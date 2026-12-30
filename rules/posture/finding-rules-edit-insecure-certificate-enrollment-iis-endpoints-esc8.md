# Edit insecure certificate enrollment IIS endpoints (ESC8)

ID: posture/finding-rules-edit-insecure-certificate-enrollment-iis-endpoints-esc8
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Edit insecure certificate enrollment IIS endpoints (ESC8) to prevent unauthorized certificate enrollment and potential compromise of your certificate infrastructure. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: For each endpoint, follow these steps: Determine whether the endpoint is necessary and in regular use. If it is not used, it is advisable to disable it. Deactivate NTLM and Negotiate authentication providers for the IIS endpoint. If NTLM cannot be disabled, enable "Require SSL" and "Require Extended Protection" for the IIS endpoint. For more information, please refer to the security advisory in the "Learn More" section.
