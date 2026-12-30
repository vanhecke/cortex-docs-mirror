# Disable Trusted Devices

ID: posture/finding-rules-disable-trusted-devices
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Opts out of the trusted devices feature for the tenant. Workday automatically enables trusted devices in the tenant. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Disable Trusted Devices' checkbox. Select an option from the list under 'Disable Trusted Devices'. Click on the 'OK' button at the bottom.
