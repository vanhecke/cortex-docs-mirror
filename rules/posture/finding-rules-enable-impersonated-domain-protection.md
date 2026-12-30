# Enable impersonated domain protection

ID: posture/finding-rules-enable-impersonated-domain-protection
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable protection against impersonated domains to prevent phishing attacks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure that all users have an assigned anti-phishing policy with ‘Enable domains to protect’, ‘Include domains I own’ and ‘Include custom domains’ options enabled, by either updating your existing policies or creating new ones. We recommend adding sender domains that you frequently interact with, even if you don't own them.
