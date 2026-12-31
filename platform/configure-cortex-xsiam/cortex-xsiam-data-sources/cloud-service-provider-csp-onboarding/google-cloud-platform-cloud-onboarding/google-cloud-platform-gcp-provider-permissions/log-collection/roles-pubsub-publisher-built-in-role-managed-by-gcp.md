# roles/pubsub.publisher (Built-in role, managed by GCP)
> Review the Google Cloud Platform (GCP) permissions that Cortex requests for the roles/pubsub.publisher (Built-in role, managed by GCP) in the Log Collection capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp, data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp

[only DSPM]

(Built-in role, managed by GCP)

[/only]

Grants permission to publish messages to the Cortex audit logs Pub/Sub topic. Cortex assigns this built-in role to the Cloud Logging sink writer identity so that audit log entries are forwarded to the dedicated Pub/Sub topic for ingestion. Access is scoped to the specific topic created during onboarding.
