# Log Computer Usage information at login

ID: posture/finding-rules-log-computer-usage-information-at-login
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Log the username and date/time at login. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Computer management option and go to "Check in " tab. Choose the recommended value for the setting "Log Computer Usage information at login" under 'Create login events'. [Enable]
