# roles/pubsub.publisher (Built-in role, managed by GCP)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > Log Collection permissions > roles/pubsub.publisher (Built-in role, managed by GCP)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex XSIAM requests for the roles/pubsub.publisher (Built-in role, managed by GCP) in the Log Collection capability.

Grants permission to publish messages to the Cortex XSIAM audit logs Pub/Sub topic. Cortex XSIAM assigns this built-in role to the Cloud Logging sink writer identity so that audit log entries are forwarded to the dedicated Pub/Sub topic for ingestion. Access is scoped to the specific topic created during onboarding.
