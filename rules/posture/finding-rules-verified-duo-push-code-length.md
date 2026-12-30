# Verified Duo Push Code Length

ID: posture/finding-rules-verified-duo-push-code-length
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sets the number of digits required in a Duo Push verification code. Helps protect against accidental or unauthorized push approvals. Recommended Value: Should be equal to [ 6 ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to Risk-Based Factor Selection. Specify the Verified Duo Push Code Length — the number of digits users must enter to verify Duo Push notifications. The default and recommended length is 6 digits. Save all changes to apply the risk-based settings.
