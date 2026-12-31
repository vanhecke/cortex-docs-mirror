# OutpostServerlessScannerConnectorRole
> Review the Google Cloud Platform (GCP) permissions that Cortex requests for the OutpostServerlessScannerConnectorRole role in the Serverless Scan capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/outpostserverlessscannerconnectorrole, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/outpostserverlessscannerconnectorrole, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/outpostserverlessscannerconnectorrole, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/outpostserverlessscannerconnectorrole, data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/outpostserverlessscannerconnectorrole

Each permission for this role applies only to the Cloud Functions and Cloud Storage objects within that scope.

| Permission | Purpose |
|---|---|
| cloudfunctions.functions.get | Retrieve metadata and configuration for Cloud Functions. Cortex uses this permission to obtain function details such as runtime, memory, and timeout for serverless security scanning. |
| cloudfunctions.functions.sourceCodeGet | Retrieve the source code of a Cloud Function. Cortex uses this permission to download and inspect function code for vulnerabilities and misconfigurations during serverless scanning. |
| storage.objects.get | Retrieve data from Cloud Storage objects. Cortex uses this permission to download function deployment packages and source code stored in buckets for security analysis. |
