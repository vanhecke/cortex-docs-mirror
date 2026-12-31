# Allow users to connect and authenticate using a secondary email
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCHUB_ORGANIZATION
FID: 160002619
FType: Allow users to connect and authenticate using a secondary email is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-connect-and-authenticate-using-a-secondary-email

## Description

This setting allows users to log in with a secondary email address. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Select your organization under 'ORGANIZATIONS' section from left panel. Click on 'Settings' from the left panel. Click on 'Security' from the left menu. Navigate to the 'Options' for the Authentication setting. Select the suggested value against 'Allow users to connect and authenticate using a secondary email'. Click the 'Save Changes' button.
