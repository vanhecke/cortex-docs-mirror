# Enable multi-factor authentication for ServiceNow

ID: posture/finding-rules-enable-multi-factor-authentication-for-servicenow
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable multi-factor authentication (MFA) for ServiceNow accounts to enhance security with additional verification steps. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.authenticate.multifactor' as true. For setting ServiceNow properties, see Add system property documentation.
