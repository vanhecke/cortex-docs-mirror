# Serverless Scan permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > Serverless Scan permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) Serverless Scan permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

These permissions allow Cortex XSIAM to perform vulnerability and code scanning of GCP serverless workloads by reading Cloud Function metadata, downloading function source code, and retrieving the corresponding deployment objects from Cloud Storage. They are bundled into a custom role, `OutpostServerlessScannerConnectorRole`, created during onboarding in your Google Cloud environment.

The following table lists the roles and policies that Cortex XSIAM uses for Serverless Scan:

| Role or policy | Description |
| --- | --- |
| [OutpostServerlessScannerConnectorRole](serverless-scan/outpostserverlessscannerconnectorrole.md) | Each permission for this role applies only to the Cloud Functions and Cloud Storage objects within that scope. |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](serverless-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp.md) | Allows the Cortex XSIAM serverless scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the scanner can perform Cloud Functions source-code reads via the `OutpostServerlessScannerConnectorRole` without requiring a long-lived service-account key. |
