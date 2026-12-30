# Enable Password expiration policies for Atlassian

ID: posture/finding-rules-enable-password-expiration-policies-for-atlassian
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Implement policies that require users to change their passwords periodically to enhance security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To set this policy: In Atlassian admin dashboard Go to Security and Authentication policies for every policy select edit and go to "Passwords expire every", check it and set the day to 30 days or lower.
