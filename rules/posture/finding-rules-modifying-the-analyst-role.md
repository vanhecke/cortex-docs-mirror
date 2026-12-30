# Modifying the "analyst" role

ID: posture/finding-rules-modifying-the-analyst-role
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Modifying the "analyst" role can cause situations in which new users are created as "analysts" with elevated permissions while considered standard "analysts" as out of the box. Create a new custom role with the desired permissions instead of changing the "analyst" out-of-the-box role. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Click on 'Administration' option from the top panel. Navigate to 'Users and Roles' section. Click on 'Roles' tab. Check role created as per suggested value.
