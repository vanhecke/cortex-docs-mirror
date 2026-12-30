# Registry Scan permissions

Path: Cortex Data Security Documentation > Onboard and configure > Cloud service provider (CSP) onboarding > Google Cloud Platform cloud onboarding > Google Cloud Platform (GCP) provider permissions > Registry Scan permissions
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/registry-scan
Products: cortex-data-security
Summary: Review the Google Cloud Platform (GCP) Registry Scan permissions that Cortex Data Security requests during cloud onboarding, organized by role and policy.
These permissions allow Cortex Data Security to perform vulnerability scanning of container images stored in Google Artifact Registry (GAR) by pulling images for analysis without modifying the registry or its contents. They are bundled into a custom role, `OutpostRegistryScannerConnectorRole`, created during onboarding in your Google Cloud environment.

The following table lists the roles and policies that Cortex Data Security uses for Registry Scan:

| Role or policy | Description |
| --- | --- |
| [OutpostRegistryScannerConnectorRole](registry-scan/outpostregistryscannerconnectorrole.md) | This role contains a single permission, which applies only to Artifact Registry repositories within that scope. |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](registry-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
