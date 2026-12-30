# Disconnects and reconnects: On-prem provisioning and on-prem MFA agents

ID: posture/finding-rules-disconnects-and-reconnects-on-prem-provisioning-and-on-prem-mfa-agents
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The notifications for on-prem provisioning and MFA agents in Okta include alerts for agent disconnections, provisioning failures, retry attempts, and reconnections, which are logged in the system log and can be configured to notify administrators of issues. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to the Okta Admin Console with the Admin account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit" and then go to the Global notifications. Checkbox Disconnects and Reconnects: On-Prem Provisioning and On-Prem MFA Agents. Click "Save".
