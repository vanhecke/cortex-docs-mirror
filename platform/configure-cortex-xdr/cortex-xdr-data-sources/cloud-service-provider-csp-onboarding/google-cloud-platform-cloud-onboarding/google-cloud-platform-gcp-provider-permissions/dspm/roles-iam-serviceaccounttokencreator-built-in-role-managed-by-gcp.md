# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)
> Review the Google Cloud Platform (GCP) permissions that Cortex XDR requests for the roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP) in the DSPM capability.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp

[shared B0033]

**Grantee:** The Cortex XDR DSPM scanner service account.

**Purpose:** Allows the Cortex XDR DSPM scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the DSPM scanner can perform Bigtable row reads and other data-classification operations via the `OutpostDSPMScannerConnectorRole` without requiring a long-lived service-account key.
