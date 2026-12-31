# Allow external communication for selected domains only
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002135
FType: Allow external communication for selected domains only is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-external-communication-for-selected-domains-only

## Description

This setting will allow external communication with specific domains, add the domains, set the permissions, and then switch on the toggle. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'External Communication' section. Select the option 'Allow selected domains only' for 'External messaging'. Click on the 'Confirm' button from 'Confirm domain permissions?' pop-up. Click on 'Allowed Domains' link. Manage domains as per the suggested value.
