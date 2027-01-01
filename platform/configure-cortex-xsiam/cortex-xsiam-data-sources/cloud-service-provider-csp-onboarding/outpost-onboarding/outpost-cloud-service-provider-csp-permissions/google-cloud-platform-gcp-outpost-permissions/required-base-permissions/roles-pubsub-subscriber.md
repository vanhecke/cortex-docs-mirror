# Pub/Sub Subscriber (roles/pubsub.subscriber)
> Review the Google Cloud role that Cortex uses to receive messages about new scan data in an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-pubsub-subscriber, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-pubsub-subscriber, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-pubsub-subscriber, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-pubsub-subscriber, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-pubsub-subscriber

Google Cloud predefined role that lets Cortex receive messages from the outpost's Pub/Sub subscription. The messages tell Cortex that new scan data is available in a communication bucket.

Created: For every outpost.
Assigned to: The Cortex service account (`cortex-engine`).
Assignment scope: The outpost's Pub/Sub subscription only.
Used by: Cortex, to find out when scan data is ready.

**`roles/pubsub.subscriber` permissions:**

| Permission | Purpose |
|---|---|
| `roles/pubsub.subscriber` | Consume messages from Pub/Sub subscriptions. This facilitates event-driven communication, allowing the Cortex Engine to receive notifications about bucket events or scanning triggers for the bucket-communication process. |
