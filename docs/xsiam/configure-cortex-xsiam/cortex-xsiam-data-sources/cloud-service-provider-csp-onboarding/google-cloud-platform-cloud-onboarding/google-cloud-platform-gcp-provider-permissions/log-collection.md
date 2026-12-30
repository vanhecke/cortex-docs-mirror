# Log Collection permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > Log Collection permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) Log Collection permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

These permissions allow Cortex XSIAM to ingest Google Cloud audit logs for threat detection and investigation. The roles below are Google-managed built-in roles.

The following table lists the roles and policies that Cortex XSIAM uses for Log Collection:

| Role or policy | Description |
| --- | --- |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](log-collection/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp.md) | Allows the Cortex XSIAM SaaS audit-logs collector to create short-lived OAuth tokens for the audit-logs service account, so that the SaaS collector can pull from the Cortex XSIAM-owned Pub/Sub subscription without requiring a long-lived service-account key. |
| [roles/pubsub.publisher (Built-in role, managed by GCP)](log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp.md) | Grants permission to publish messages to the Cortex XSIAM audit logs Pub/Sub topic. |
| [roles/pubsub.subscriber (Built-in role, managed by GCP)](log-collection/roles-pubsub-subscriber-built-in-role-managed-by-gcp.md) | Grants Cortex XSIAM the ability to consume messages from a Pub/Sub subscription, enabling the Cortex XSIAM audit logs service account to ingest audit log messages from the specific subscription created during onboarding. |
