# Deploy a log collector to discover shadow IT activity
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000341
FType: Deploy a log collector to discover shadow IT activity is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/deploy-a-log-collector-to-discover-shadow-it-activity

## Description

Use a log collector to identify and monitor unauthorized IT activities and resources (shadow IT) within the network. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Defender for Cloud Apps portal, go to the Automatic log upload page. In the Data sources tab, select Add data source to create a data source for your appliance. In the Log collector tab, select Add log collector to add a new one. Follow the instructions provided to deploy Docker and the log collector container.
