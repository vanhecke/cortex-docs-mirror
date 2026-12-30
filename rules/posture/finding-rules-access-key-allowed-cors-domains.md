# Access key allowed CORS Domains

ID: posture/finding-rules-access-key-allowed-cors-domains
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

You can restrict the API request only from certain domains by adding domain to allowlist. Sumo Logic will then only accept requests if the header matches a domain on the allowlist. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on 'Administration' option from the top panel. Navigate to 'Account Security Settings'. Click on the 'Access key' tab. Click On Add access key and check for setting 'Allowed CORS Domains'. Make changes as per suggested value.
