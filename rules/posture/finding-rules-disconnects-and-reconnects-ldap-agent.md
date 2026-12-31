# Disconnects and reconnects: LDAP Agent
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000093
FType: LDAP Agent experiencing intermittent disconnections
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disconnects-and-reconnects-ldap-agent

## Description

Informs administrators about the disconnection and reconnection events between Okta and the LDAP agent. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to the Okta Admin Console using the Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit", then go to Global notifications. Checkbox Disconnects and reconnects to the LDAP Agent. Click save.
