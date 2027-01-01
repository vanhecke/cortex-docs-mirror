# Data Security Posture Management (DSPM) permissions
> Review the Google Cloud permissions that Cortex XSIAM uses for DSPM scans in an outpost, organized by role.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm

DSPM permissions let the outpost scan your data stores for sensitive data. Cortex XSIAM creates temporary copies of the data in the outpost project, scans them there, and deletes them after the scan.

The following table lists the roles that DSPM uses:

| Role or policy | Description | Created |
|---|---|---|
| [DSPM BigQuery role (dspmBigQuery\_{suffix})](dspm/dspmbigquery.md) | Lets Cortex XSIAM run BigQuery jobs that export data for scans. The jobs run in the outpost project. | For every outpost |
| [DSPM Cloud KMS role (dspmCloudKMS\_{suffix})](dspm/dspmcloudkms.md) | Lets Cortex XSIAM create and manage the encryption keys for scans. Covers only the outpost project. | For every outpost |
| [DSPM Cloud SQL role (dspmCloudSql\_{suffix})](dspm/dspmcloudsql.md) | Lets Cortex XSIAM create, manage, and delete the temporary Cloud SQL instances for scans. Covers only the outpost project. | For every outpost |
| [Secret management role (dspmSecretManager\_{suffix})](dspm/dspmsecretmanager.md) | Lets Cortex XSIAM create, update, and delete the secrets that store credentials for scans. Covers only the outpost project, and doesn't include permission to read the secret values. | For every outpost |
| [Monitored project (customer-granted)](dspm/monitored-project-customer-granted.md) | Permissions that apply in the project that you monitor, not in the outpost project. | By you, in the project that you monitor. The outpost template doesn't create these permissions. |
| [Bigtable Reader (roles/bigtable.reader)](dspm/roles-bigtable-reader.md) | Lets the DSPM scanner read Bigtable data in the outpost project. Read-only. | For every outpost |
| [Cloud KMS CryptoKey Encrypter/Decrypter (roles/cloudkms.cryptoKeyEncrypterDecrypter)](dspm/roles-cloudkms-cryptokeyencrypterdecrypter.md) | Lets Cortex XSIAM encrypt and decrypt data for scans with Cloud KMS keys. Covers only the outpost project. | For every outpost |
| [Cloud KMS Viewer (roles/cloudkms.viewer)](dspm/roles-cloudkms-viewer.md) | Lets Cortex XSIAM read information about the Cloud KMS keys and key rings in the outpost project. Read-only. | For every outpost |
| [Cloud SQL Client (roles/cloudsql.client)](dspm/roles-cloudsql-client.md) | Lets the DSPM scanner connect to Cloud SQL instances. Covers only the outpost project. | For every outpost |
| [Secret Manager Secret Accessor (roles/secretmanager.secretAccessor)](dspm/roles-secretmanager-secretaccessor.md) | Lets the DSPM scanner read the credentials for scans. Covers only the outpost project. | For every outpost |
| [Service Networking Service Agent (roles/servicenetworking.serviceAgent)](dspm/roles-servicenetworking-serviceagent.md) | Lets Google Cloud set up private connections to Cloud SQL. Covers only the outpost project. | For every outpost |
