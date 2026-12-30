# Enabled 'email notification delivery for this enterprise is restricted to verified or approved domains' for Github

ID: posture/finding-rules-enabled-email-notification-delivery-for-this-enterprise-is-restricted-to-verified-or-approved
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Restrict email notifications in GitHub to verified or approved domains only, enhancing email security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Security > Verified & approved domains. Add a new domain and verify it. Check "Restrict email notifications to only approved or verified domains." option.
