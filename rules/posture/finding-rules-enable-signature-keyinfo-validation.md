# Enable Signature KeyInfo Validation

ID: posture/finding-rules-enable-signature-keyinfo-validation
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Workday compares the optional SAML keyInfo element in incoming SAML messages with the stored SAML public key of your tenant. If the values don't match, Workday rejects the authentication request and records an error message on the Signons and Attempted Signons report. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable Signature KeyInfo Validation' checkbox. Select an option from the list under 'Enable Signature KeyInfo Validation'. Click on the 'OK' button at the bottom.
