# Guest invite restrictions

ID: posture/finding-rules-guest-invite-restrictions
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting controls who can invite guests to your directory to collaborate on resources secured by your company, such as SharePoint sites or Azure resources. Recommended Value: Should be equal to [ Only users assigned to specific admin roles can invite guest users ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Users->User Settings from left panel. Navigate to External users. Navigate to Guest invite settings. Click on "Manage external collaboration settings". Select radio option "Only users assigned to specific admin roles can invite guest users" under"Guest invite restrictions". Click on "Save".
