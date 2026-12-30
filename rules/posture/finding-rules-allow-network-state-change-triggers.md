# Allow Network State Change Triggers

ID: posture/finding-rules-allow-network-state-change-triggers
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Check for policies with a 'Network State Change' trigger when a network change occurs, such as a network connection change, a computer name change, or an IP address change. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Computer management option and go to "Check in " tab. Choose the recommended value for the setting "Allow Network State Change Triggers". [Enable]
