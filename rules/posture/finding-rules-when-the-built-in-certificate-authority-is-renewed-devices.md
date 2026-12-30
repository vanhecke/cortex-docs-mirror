# When the built-in certificate authority is renewed [Devices]

ID: posture/finding-rules-when-the-built-in-certificate-authority-is-renewed-devices
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Refers to how Jamf Pro handles the renewal of device identity certificates after the CA itself is renewed. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "MDM Profile settings" tab. Under 'MDM Profile Renewal for devices' go to "when the built-in certificate authority is renewed". Choose the recommended value for this setting. [Enable]
