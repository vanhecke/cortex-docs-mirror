# Disconnects and reconnects: AD Agent
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000092
FType: AD Agent experiencing intermittent disconnections
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disconnects-and-reconnects-ad-agent

## Description

Notifies administrators of any disruptions or reconnections between Okta and their active Directory (AD) agent. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Okta Admin Console with your Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit", then go to the Global notifications. Checkbox disconnects and reconnects: AD agent. Click "Save".
