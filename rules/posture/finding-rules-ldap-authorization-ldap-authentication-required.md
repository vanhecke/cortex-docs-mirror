# LDAP Authorization (LDAP Authentication required)

ID: posture/finding-rules-ldap-authorization-ldap-authentication-required
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The setting allows database users to be managed at the LDAP group level. LDAP groups can be managed in the project-level Access Manager and be assigned a specific set of privileges. All database users in an LDAP group can authenticate to dedicated (M10 or higher) Atlas clusters with those privileges. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Navigate to 'Projects'. Click on any 'Project Name'. Navigate to 'Database & Network Access' under the 'Security' section from the left side panel. Navigate to 'Advanced' from the new left side panel of 'Database & Network Access'. Toggle the 'LDAP Authorization (LDAP Authentication required)' to the suggested value. Click on 'Save'.
