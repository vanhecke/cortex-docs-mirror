# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > Serverless Scan permissions > roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex XSIAM requests for the roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP) in the Serverless Scan capability.

**Binding scope:** The single `outpost_scanner_service_account` (named `ctsc-<resource_suffix>` in the host project). The binding is created as a Terraform `google_service_account_iam_member` resource and is **not** propagated to the organization, folder, or project.

**Grantee:** The Cortex XSIAM serverless scanner service account.

**Purpose:** Allows the Cortex XSIAM serverless scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the scanner can perform Cloud Functions source-code reads via the `OutpostServerlessScannerConnectorRole` without requiring a long-lived service-account key.
