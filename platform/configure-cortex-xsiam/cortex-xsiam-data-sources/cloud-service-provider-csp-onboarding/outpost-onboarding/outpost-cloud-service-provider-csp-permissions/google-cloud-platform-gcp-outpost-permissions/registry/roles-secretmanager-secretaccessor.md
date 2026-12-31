# roles/secretmanager.secretAccessor
> Review the Google Cloud Platform (GCP) outpost permissions that Cortex XSIAM requests for the roles/secretmanager.secretAccessor role in the Registry module.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/registry/roles-secretmanager-secretaccessor

The following GCP permissions are granted by the `roles/secretmanager.secretAccessor` role.

| Permission | Description |
|---|---|
| `roles/secretmanager.secretAccessor` | Read secret values from Secret Manager. This permission allows the DSPM scanner or container registry scanner to retrieve credentials needed to access Cloud SQL databases, customer container registries, or other protected resources. |
