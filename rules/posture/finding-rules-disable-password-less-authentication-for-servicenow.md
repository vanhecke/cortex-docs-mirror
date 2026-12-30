# Disable password-less authentication for ServiceNow

ID: posture/finding-rules-disable-password-less-authentication-for-servicenow
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prohibit password-less authentication in ServiceNow to ensure that all users authenticate with a password. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.login.no_blank_password' as true. For setting ServiceNow properties, see Add system property documentation.
