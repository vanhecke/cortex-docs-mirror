# Disconnects and reconnects: IWA Agent
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000091
FType: IWA Agent experiencing intermittent disconnections
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disconnects-and-reconnects-iwa-agent

## Description

Alerts triggered by intermittent disconnections and reconnections between Okta and the Identity Web Authentication (IWA) agent. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to the Okta Admin Console using the Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit" to go to the Global notifications. Checkbox disconnects and reestablishes; IWA Agent. Click, save.
