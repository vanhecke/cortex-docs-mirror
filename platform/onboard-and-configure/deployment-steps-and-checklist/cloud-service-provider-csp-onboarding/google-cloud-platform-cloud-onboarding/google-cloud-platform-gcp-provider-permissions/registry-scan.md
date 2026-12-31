# Registry Scan permissions
> Review the Google Cloud Platform (GCP) Registry Scan permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/registry-scan, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/registry-scan

These permissions allow Cortex to perform vulnerability scanning of container images stored in Google Artifact Registry (GAR) by pulling images for analysis without modifying the registry or its contents. They are bundled into a custom role, `OutpostRegistryScannerConnectorRole`, created during onboarding in your Google Cloud environment.

The following table lists the roles and policies that Cortex uses for Registry Scan:

| Role or policy | Description |
|---|---|
| [OutpostRegistryScannerConnectorRole](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/registry-scan/outpostregistryscannerconnectorrole.md) | This role contains a single permission, which applies only to Artifact Registry repositories within that scope. |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](registry-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp.md) | Allows the Cortex registry scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the scanner can pull Artifact Registry container images via the `OutpostRegistryScannerConnectorRole` without requiring a long-lived service-account key. |
