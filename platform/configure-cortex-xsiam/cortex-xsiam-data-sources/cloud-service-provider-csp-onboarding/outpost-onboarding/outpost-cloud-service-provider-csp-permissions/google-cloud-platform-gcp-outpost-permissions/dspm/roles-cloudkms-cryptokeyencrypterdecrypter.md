# roles/cloudkms.cryptoKeyEncrypterDecrypter
> Review the Google Cloud Platform (GCP) outpost permissions that Cortex requests for the roles/cloudkms.cryptoKeyEncrypterDecrypter role in the DSPM module.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudkms-cryptokeyencrypterdecrypter, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudkms-cryptokeyencrypterdecrypter, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudkms-cryptokeyencrypterdecrypter, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudkms-cryptokeyencrypterdecrypter, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudkms-cryptokeyencrypterdecrypter

The following GCP permissions are granted by the `roles/cloudkms.cryptoKeyEncrypterDecrypter` role.

| Permission | Description |
|---|---|
| `roles/cloudkms.cryptoKeyEncrypterDecrypter` | Encrypt and decrypt data using Cloud KMS keys. This is essential for the DSPM scanner VM to handle encrypted data securely during scanning operations and to ensure communication artifacts remain protected. |
