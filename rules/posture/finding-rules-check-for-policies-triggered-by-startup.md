# Check for policies triggered by startup

ID: posture/finding-rules-check-for-policies-triggered-by-startup
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Ensure that computers check for policies triggered by startup. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Computer management option and go to "Check in " tab. Choose the recommended value for the setting "Check for policies triggered by startup" under 'Create startup script'. [Enable]
