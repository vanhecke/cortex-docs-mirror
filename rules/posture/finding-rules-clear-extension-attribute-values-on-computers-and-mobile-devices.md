# Clear extension attribute values on computers and mobile devices

ID: posture/finding-rules-clear-extension-attribute-values-on-computers-and-mobile-devices
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Clears all values for extension attributes from computer and mobile device inventory information during re-enrollment. This does not apply to extension attributes populated by scripts or Directory Service Attribute Mapping. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "re-enrollment" tab. Choose the recommended value for the setting "Clear extension attribute values on computers and mobile devices". [Disable]
