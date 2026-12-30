# Enhance password requirements for Okta

ID: posture/finding-rules-enhance-password-requirements-for-okta
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Strengthen password requirements for Okta accounts to ensure higher security standards. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In Okta's dashboard - Go to Security > Authentication panel. Under the "Password" tab. Select "Edit" the policy and check the additional complexity requirement options. Lower case, letter Upper case, letter Number (0-9), Symbol (e.g., !@#$%^&*), Does not contain part of username, Does not contain first name and Does not contain last name. Minimum length" should be equal or above 8 characters.
