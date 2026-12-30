# Serverless Scan permissions

Path: Cortex Data Security Documentation > Onboard and configure > Cloud service provider (CSP) onboarding > Google Cloud Platform cloud onboarding > Google Cloud Platform (GCP) provider permissions > Serverless Scan permissions
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan
Products: cortex-data-security
Summary: Review the Google Cloud Platform (GCP) Serverless Scan permissions that Cortex Data Security requests during cloud onboarding, organized by role and policy.
These permissions allow Cortex Data Security to perform vulnerability and code scanning of GCP serverless workloads by reading Cloud Function metadata, downloading function source code, and retrieving the corresponding deployment objects from Cloud Storage. They are bundled into a custom role, `OutpostServerlessScannerConnectorRole`, created during onboarding in your Google Cloud environment.

The following table lists the roles and policies that Cortex Data Security uses for Serverless Scan:

| Role or policy | Description |
| --- | --- |
| [OutpostServerlessScannerConnectorRole](serverless-scan/outpostserverlessscannerconnectorrole.md) | Each permission for this role applies only to the Cloud Functions and Cloud Storage objects within that scope. |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](serverless-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
