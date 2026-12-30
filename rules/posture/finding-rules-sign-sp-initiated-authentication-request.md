# Sign SP-initiated Authentication Request

ID: posture/finding-rules-sign-sp-initiated-authentication-request
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Workday signs authentication request messages with the private key (x509 Private Key Pair). You need to provide the public key to your SAML providers. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Sign SP-initiated Authentication Request' checkbox. Select an option from the list under 'Sign SP-initiated Authentication Request'. Click on the 'OK' button at the bottom.
