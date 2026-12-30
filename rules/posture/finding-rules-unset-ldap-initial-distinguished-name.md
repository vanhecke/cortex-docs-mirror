# Unset LDAP Initial Distinguished Name

ID: posture/finding-rules-unset-ldap-initial-distinguished-name
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The Distinquished Name (DN) of an account that will be used for initial access to LDAP directory. For example, a possible DN string for user 'joe' could be: cn=joe,dc=service-now,dc=com\r\n. Recommended Value: Should be equal to [ ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.ldap.initial.dn'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
