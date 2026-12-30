# Disconnects and reconnects: LDAP Agent

ID: posture/finding-rules-disconnects-and-reconnects-ldap-agent
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Informs administrators about the disconnection and reconnection events between Okta and the LDAP agent. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to the Okta Admin Console using the Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit", then go to Global notifications. Checkbox Disconnects and reconnects to the LDAP Agent. Click save.
