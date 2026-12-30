# OutpostDSPMScannerConnectorRole

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > DSPM permissions > OutpostDSPMScannerConnectorRole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/outpostdspmscannerconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/outpostdspmscannerconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/outpostdspmscannerconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/outpostdspmscannerconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/outpostdspmscannerconnectorrole
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex XSIAM requests for the OutpostDSPMScannerConnectorRole role in the DSPM capability.

The following table lists the permissions in the `OutpostDSPMScannerConnectorRole` role and their purposes:

| Permission | Purpose |
| --- | --- |
| bigtable.instances.get | Retrieve Bigtable instance metadata from the Outpost scanner runner. Cortex XSIAM grants this permission to the scanner service account (impersonated via the DSPM scanner service account) so that the off-host scanner can locate the target instance before reading rows for data classification, without granting the scanner direct access to the broader Cortex XSIAM platform role. |
| bigtable.tables.get | Retrieve Bigtable table metadata (schema, column families) from the Outpost scanner runner. Cortex XSIAM uses this on the scanner-side service account so that table layout can be inspected immediately before row reads, keeping the role surface area of the platform service account smaller. |
| bigtable.tables.readRows | Read row data from Bigtable tables for sensitive-data classification. Cortex XSIAM grants this permission to the Outpost scanner-side service account only, so that the production-data read path is isolated from the connector / control-plane service account. |
