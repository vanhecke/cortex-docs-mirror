# Concurrent Sessions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_ONE_ORGANIZATION
FID: 160002952
FType: Concurrent Sessions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/concurrent-sessions

## Description

Users will be allowed only the chosen number of active sessions at a time. Recommended Value: At most [ 2 ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of the 'Configure Settings' in the upper right corner. Click on 'Security' from the extended left panel. Click on 'Getting started' under the 'Security Policies' tab. Click on 'Default Policy' & the side dashboard will open. Click on the 'Advanced Settings' tab. Navigate to the 'Concurrent Sessions' section. Select the suggested value for the 'Concurrent Sessions' dropdown.
