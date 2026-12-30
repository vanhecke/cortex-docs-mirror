# Authorized Domain

ID: posture/finding-rules-authorized-domain
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allows the users with this specified email domain can join the account themselves without an invitation. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the 'Profile icon' at the bottom left corner. Click on the 'Administration' option. Click on 'Security' from the left panel. Navigate to 'Email & Password' section under the Login tab. Navigate to the 'Authorized Domain'. Select checkbox for 'Enable the Authorized Domain option for the following domain:' setting. Enter the domain name in the text box next to the 'Enable the Authorized Domain option for the following domain setting' checkbox. Click on the 'Save changes' button.
