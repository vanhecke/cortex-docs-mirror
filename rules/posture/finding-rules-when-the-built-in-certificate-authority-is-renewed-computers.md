# When the built-in certificate authority is renewed [Computers]

ID: posture/finding-rules-when-the-built-in-certificate-authority-is-renewed-computers
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Defines what should happen on Mac computers when Jamf Pro’s built-in Certificate Authority (CA) is renewed. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "MDM Profile settings" tab. Under 'MDM Profile Renewal for computers' go to "when the built-in certificate authority is renewed". Choose the recommended value for this setting. [Enable]
