# roles/pubsub.publisher (Built-in role, managed by GCP)

Path: Cortex Data Security Documentation > Onboard and configure > Cloud service provider (CSP) onboarding > Google Cloud Platform cloud onboarding > Google Cloud Platform (GCP) provider permissions > Log Collection permissions > roles/pubsub.publisher (Built-in role, managed by GCP)
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp
Products: cortex-data-security
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex Data Security requests for the roles/pubsub.publisher (Built-in role, managed by GCP) in the Log Collection capability.
(Built-in role, managed by GCP)

Grants permission to publish messages to the Cortex Data Security audit logs Pub/Sub topic. Cortex Data Security assigns this built-in role to the Cloud Logging sink writer identity so that audit log entries are forwarded to the dedicated Pub/Sub topic for ingestion. Access is scoped to the specific topic created during onboarding.
