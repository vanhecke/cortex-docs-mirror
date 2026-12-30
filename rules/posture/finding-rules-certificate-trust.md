# Certificate Trust

ID: posture/finding-rules-certificate-trust
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Validates and only trusts certificates that can be verified against the JVM certificate store. Self-signed and enterprise-signed certificates are not trusted. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'com.glide.communications.trustmanager_trust_all'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
