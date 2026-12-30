# Enable for institutionally owned computers

ID: posture/finding-rules-enable-for-institutionally-owned-computers
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allow Macs that are owned by your organization (not personal/BYOD) to be enrolled through User-Initiated Enrollment. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'Computers' tab go to "Enable for institutionally owned computers". Choose the recommended value for this setting. [Disable]
