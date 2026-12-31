# Allow Slack users to declare incidents without a connected Datadog account
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000215
FType: Allow Slack users to declare incidents without a connected Datadog account is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-slack-users-to-declare-incidents-without-a-connected-datadog-account

## Description

Anyone in your Slack workspace can run /datadog incident to declare incidents even if they haven’t connected their account; unconnected users are assigned a generic “Slack app user” as incident commander. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to Incidents > Settings. Enable Slack if not enabled. Toggle to enable Allow Slack users to declare incidents without a connected Datadog account. Additionally you can check box Include Slack workspace guests. Save.
