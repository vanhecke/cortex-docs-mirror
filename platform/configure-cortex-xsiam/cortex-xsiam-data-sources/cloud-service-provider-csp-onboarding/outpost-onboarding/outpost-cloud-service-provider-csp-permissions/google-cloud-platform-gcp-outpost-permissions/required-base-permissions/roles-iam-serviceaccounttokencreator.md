# Service Account Token Creator (roles/iam.serviceAccountTokenCreator)
> Review the Google Cloud role that Cortex uses to get short-lived credentials for an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-iam-serviceaccounttokencreator, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-iam-serviceaccounttokencreator, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-iam-serviceaccounttokencreator, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-iam-serviceaccounttokencreator, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-iam-serviceaccounttokencreator

Google Cloud predefined role that lets Cortex get short-lived credentials for the `cortex-engine` service account in the outpost. Cortex also uses the role to create signed URLs for the communication buckets.

Created: For every outpost.
Assigned to: The Cortex CTS service account and the `cortex-engine` service account.
Assignment scope: The `cortex-engine` service account only.
Used by: Cortex, to access the outpost and create signed URLs.

**`roles/iam.serviceAccountTokenCreator` permissions:**

| Permission | Purpose |
|---|---|
| `roles/iam.serviceAccountTokenCreator` | Create OAuth2 access tokens or OpenID Connect ID tokens. This allows the CTS service account to impersonate the Cortex Engine service account, facilitating the secure trust chain between the Cortex Platform and the Outpost. |
