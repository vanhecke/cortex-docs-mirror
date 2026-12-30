# Deny Internal Access to Explicit External Roles

ID: posture/finding-rules-deny-internal-access-to-explicit-external-roles
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This property prevents external users from being assigned the snc_internal role. When "glide.security.explicit_roles.enable_internal_user_blacklist" is set to the recommended value of "true", then it enforces the parameters of the maint-protected "glide.security.explicit_roles.internal_user_blacklist" property which assigns the 'snc_external' role to a list of untrusted user classes. If the value is set to false, the "glide.security.explicit_roles.internal_user_blacklist" property is ignored. Misconfiguration of this property increases the risk that an external user account gains access to internal information. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.security.explicit_roles.enable_internal_user_blacklist'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
