# Protection - Identity Protection - Allow on-premises password change to reset user risk

ID: posture/finding-rules-protection-identity-protection-allow-on-premises-password-change-to-reset-user-risk
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When this setting is enabled, changing or resetting a user's password on-premises will reset the user's risk. Please evaluate before enabling this setting. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Protection. Navigate to Identity Protection. Navigate to settings. Check "Enable" check box under "Allow on-premises password change to reset user risk". Click on "Save".
