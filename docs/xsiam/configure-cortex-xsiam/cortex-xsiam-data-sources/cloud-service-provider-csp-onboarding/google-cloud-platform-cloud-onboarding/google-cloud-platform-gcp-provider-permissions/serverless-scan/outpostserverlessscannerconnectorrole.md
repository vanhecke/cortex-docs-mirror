# OutpostServerlessScannerConnectorRole

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > Serverless Scan permissions > OutpostServerlessScannerConnectorRole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/outpostserverlessscannerconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/outpostserverlessscannerconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/outpostserverlessscannerconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/outpostserverlessscannerconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/outpostserverlessscannerconnectorrole
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex XSIAM requests for the OutpostServerlessScannerConnectorRole role in the Serverless Scan capability.

Each permission for this role applies only to the Cloud Functions and Cloud Storage objects within that scope.

| Permission | Purpose |
| --- | --- |
| cloudfunctions.functions.get | Retrieve metadata and configuration for Cloud Functions. Cortex XSIAM uses this permission to obtain function details such as runtime, memory, and timeout for serverless security scanning. |
| cloudfunctions.functions.sourceCodeGet | Retrieve the source code of a Cloud Function. Cortex XSIAM uses this permission to download and inspect function code for vulnerabilities and misconfigurations during serverless scanning. |
| storage.objects.get | Retrieve data from Cloud Storage objects. Cortex XSIAM uses this permission to download function deployment packages and source code stored in buckets for security analysis. |
