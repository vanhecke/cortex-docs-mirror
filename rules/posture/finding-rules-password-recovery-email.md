# Password Recovery Email

ID: posture/finding-rules-password-recovery-email
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This allows users to reset their password with a different email than their organization email. Password reset emails will be sent to both email addresses and resetting from the recovery email requires the user to authenticate with MFA. Recovery Email will always be editable by users in the User Portal. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to 'Password Recovery Email' section. Update the 'Enable Password Recovery Email for users' checkbox as the recommended value. Click 'Save' button.
