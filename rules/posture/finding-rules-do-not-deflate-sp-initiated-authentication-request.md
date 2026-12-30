# Do Not Deflate SP-initiated Authentication Request

ID: posture/finding-rules-do-not-deflate-sp-initiated-authentication-request
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Select this check box to ensure that Workday doesn't deflate the message again if the IdP deflates the authentication request message. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Do Not Deflate SP-initiated Authentication Request' checkbox. Select an option from the list under 'Do Not Deflate SP-initiated Authentication Request'. Click on the 'OK' button at the bottom.
