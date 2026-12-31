# roles/secretmanager.secretAccessor
> Review the Google Cloud Platform (GCP) outpost permissions that Cortex XDR requests for the roles/secretmanager.secretAccessor role in the Registry module.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/registry/roles-secretmanager-secretaccessor

The following GCP permissions are granted by the `roles/secretmanager.secretAccessor` role.

| Permission | Description |
|---|---|
| `roles/secretmanager.secretAccessor` | Read secret values from Secret Manager. This permission allows the DSPM scanner or container registry scanner to retrieve credentials needed to access Cloud SQL databases, customer container registries, or other protected resources. |
