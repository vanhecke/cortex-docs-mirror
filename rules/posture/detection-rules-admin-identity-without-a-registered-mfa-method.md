# Admin Identity Without a Registered MFA Method
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: SAAS_IDENTITY
Assets: AHAIO_USER; ANTHROPIC_USER; APOLLO_USER; ASANA_USER; ATLASSIAN_USER; AUTH0_USER; BAMBOOHR_USER; BOX_USER; BUSINESSMAP_USER; CISCO_MERAKI_USER; CLICKUP_USER; CLOUDFLARE_USER; COUCHBASE_USER; DATABRICKS_USER; DATADOG_USER; DOCUSIGN_USER; ELASTIC_USER; ENTRAID_USER; ENVOY_USER; GITHUB_USER; GITLAB_USER; GOOGLE_ANALYTICS_USER; GOOGLE_WORKSPACE_USER; GRAFANA_USER; INTERCOM_USER; JAMF_PRO_USER; JUMPCLOUD_USER; KUSTOMER_USER; LASTPASS_USER; MIRO_USER; MONDAY_USER; MONGODB_ATLAS_USER; MULESOFT_USER; MURAL_USER; ONELOGIN_USER; QUALTRICS_USER; REDIS_LABS_USER; SALESFORCE_USER; SEGMENT_USER; SENTRY_USER; SERVICENOW_USER; SLACK_USER; SMARTSHEET_USER; SNOWFLAKE_USER; SUMOLOGIC_USER; TERRAFORM_USER; WEBEX_USER; WORKDAY_USER; ZENDESK_USER; ZOOM_USER
FID: 200000007
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110); T1110.001 (T1110.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/admin-identity-without-a-registered-mfa-method

## Description

Identifies an admin identity that has no MFA method registered. MFA protects against password-based attacks. Without MFA, the identity is at risk of takeover, which can compromise the entire organization. Because administrators possess elevated privileges and broader access to critical systems, a compromised admin identity can cause significantly more damage than a standard identity.

## Remediation

Manual steps: Aha.io User, Anthropic User, Apollo User +47 more - Enforce MFA registration for the identity in the management console of the SaaS provider that owns it: Sign in to the management console of the identity provider that owns {entity}. Use the built-in MFA enrollment tools to require all identities to register an MFA method. Make sure to exclude emergency access accounts. Limit the snooze or skip period so identities cannot postpone the enrollment for a long time. Verify that {entity} has registered at least one MFA method.
