# Restrict access to custom metadata types

ID: posture/finding-rules-restrict-access-to-custom-metadata-types
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Indicates whether custom metadata type values are available only to Apex, flow, and formula operations (true) or exposed in other contexts such as through the Enterprise WSDL or SOAP API (false). This field has a default value of false. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Schema Settings' in the quick find box and go to it. Set the switch next to 'Restrict access to custom metadata types' to the suggested value.
