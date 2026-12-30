# Create an OAuth app policy to notify you about new OAuth applications

ID: posture/finding-rules-create-an-oauth-app-policy-to-notify-you-about-new-oauth-applications
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set up an OAuth app policy to receive notifications about new OAuth applications, ensuring they are reviewed and approved. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Defender for Cloud Apps portal, go to the OAuth app policy page. Select the policy severity and application (if relevant). Select filters according to your business requirements. (Optional) Configure alerts settings such as email and text message notifications. (Optional) Configure governance actions to revoke the app.
