# Duo Mobile Passcodes

ID: posture/finding-rules-duo-mobile-passcodes
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Generates one-time codes in app; useful backup but less secure than push or hardware tokens. Cannot be disabled if recently used to log in to prevent lockout. To disable, log out and authenticate with a different method first. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Navigate to Users > Administrators > Administrator Login Settings. Find the option labeled Duo Mobile Passcodes. To enable, check the box;. Click Save.
