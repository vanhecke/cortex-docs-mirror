# Enable SSL in LDAP Authentication

ID: posture/finding-rules-enable-ssl-in-ldap-authentication
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This property controls the enablement of TLS encryption for LDAP authentication requests sent over the network. If "glide.ldap.use.ssl" is not set to the recommended value of "true", then LDAP authentication is susceptible to Person-in-the-Middle attacks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.ldap.use.ssl'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
