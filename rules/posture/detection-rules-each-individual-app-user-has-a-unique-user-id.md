# Each individual app user has a unique user ID
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE; JUMPCLOUD_ORGANIZATION; MICROSOFT_TEAMS_TENANT; OKTA_INSTANCE; SPLUNK_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/each-individual-app-user-has-a-unique-user-id

## Description

To ensure that each individual is accountable for the actions they perform within an app, and to make sure that you can track a user down if there is a breach or other security incident, ensure that every individual user has a unique user ID.

## Remediation

Jamf Pro: JamfPro Instance - Please follow steps below to remediate violation for : Enable for institutionally owned computers JumpCloud: Jumpcloud Organization - Please follow steps below to remediate violation for : UID/GID Management Microsoft 365: Microsoft Teams Tenant - Please follow steps below to remediate violation for : Read receipts Okta: Okta Instance - Please follow steps below to remediate violation for : Multiple Identifiers Splunk: Splunk Instance - Please follow steps below to remediate violation for : Username For SMTP Authentication
