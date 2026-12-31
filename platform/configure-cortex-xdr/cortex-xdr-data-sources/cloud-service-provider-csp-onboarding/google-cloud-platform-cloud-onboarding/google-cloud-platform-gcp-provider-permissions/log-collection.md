# Log Collection permissions
> Review the Google Cloud Platform (GCP) Log Collection permissions that Cortex XDR requests during cloud onboarding, organized by role and policy.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection

These permissions allow Cortex XDR to ingest Google Cloud audit logs for threat detection and investigation. The roles below are Google-managed built-in roles.

The following table lists the roles and policies that Cortex XDR uses for Log Collection:

| Role or policy | Description |
|---|---|
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](log-collection/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp.md) | Allows the Cortex XDR SaaS audit-logs collector to create short-lived OAuth tokens for the audit-logs service account, so that the SaaS collector can pull from the Cortex XDR-owned Pub/Sub subscription without requiring a long-lived service-account key. |
| [roles/pubsub.publisher (Built-in role, managed by GCP)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp.md) | Grants permission to publish messages to the Cortex XDR audit logs Pub/Sub topic. |
| [roles/pubsub.subscriber (Built-in role, managed by GCP)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-subscriber-built-in-role-managed-by-gcp.md) | Grants Cortex XDR the ability to consume messages from a Pub/Sub subscription, enabling the Cortex XDR audit logs service account to ingest audit log messages from the specific subscription created during onboarding. |
