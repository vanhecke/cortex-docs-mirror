# Restricted Profile Cloning

ID: posture/finding-rules-restricted-profile-cloning
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When enabled (true), only permissions accessible to your org are enabled when you clone profiles. When disabled (false), all permissions currently enabled in the source profile are also enabled for the cloned profile, even if your org can't currently access them. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Sharing Settings' in the quick find box and go to it. Set the switch next to 'Restricted Profile Cloning' to the suggested value.
