# Show all verification method registration options instead of starting with Salesforce Authenticator

ID: posture/finding-rules-show-all-verification-method-registration-options-instead-of-starting-with-salesforce-authenticator
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Indicates which screen users see first when they're prompted to register a verification method for multi-factor authentication (MFA). If true, users see a list of all supported verification methods. If false, users see only the Salesforce Authenticator option. To see a list of all supported verification methods, users must navigate to a new page. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From Setup, in the Quick Find box, enter Identity, and select Identity Verification. Select or deselect Show all verification method registration options instead of starting with Salesforce Authenticator. Save your changes.
