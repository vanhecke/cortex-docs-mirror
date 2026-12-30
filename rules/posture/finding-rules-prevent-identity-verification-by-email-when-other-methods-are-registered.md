# Prevent identity verification by email when other methods are registered

ID: posture/finding-rules-prevent-identity-verification-by-email-when-other-methods-are-registered
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prevents identity verification by email for users who have registered other verification methods, such as SMS or Salesforce Authenticator. If no other verification methods are configured, users are verified by email. By default, this setting is disabled (false) for existing orgs. For new orgs, this setting is enabled (true) by default. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Data Protection and Privacy' in the quick find box and go to it. Set the suggested value for the 'Make data protection details available in records' check box. Click 'save.'
