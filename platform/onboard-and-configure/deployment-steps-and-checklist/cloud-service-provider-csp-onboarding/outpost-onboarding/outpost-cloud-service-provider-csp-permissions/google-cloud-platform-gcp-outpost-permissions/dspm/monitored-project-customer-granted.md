# Monitored project (customer-granted)
> Review the Google Cloud permissions that Cortex uses in monitored projects for DSPM outpost scans.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/monitored-project-customer-granted, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/monitored-project-customer-granted

These permissions apply in the Google Cloud project that you monitor, not in the outpost project. Cortex uses them at runtime for DSPM scans.

Created: By you, in the project that you monitor. The outpost template doesn't create these permissions.
Assignment scope: The project that you monitor.
Used by: Cortex and the scanner VMs, for DSPM scans.

**Monitored project permissions:**

| Permission | Purpose |
|---|---|
| `cloudsql.instances.connect` | Connect to a Cloud SQL instance. This permission allows the scanner to establish a connection to the database instance to perform data scanning and classification. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `cloudsql.instances.createTagBinding` | Apply tags to a Cloud SQL instance. This is used to tag temporary instances created for scanning, facilitating resource tracking, cost allocation, and automated cleanup. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `cloudsql.instances.deleteTagBinding` | Remove tags from a Cloud SQL instance. This is used during the lifecycle management of the temporary scanning instance to update or clean up metadata. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `cloudsql.instances.listTagBindings` | List tags on a Cloud SQL instance. This is used to verify that the correct tags are applied to the temporary scanning instance for tracking purposes. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `cloudsql.instances.login` | Log into a Cloud SQL instance. This permission is required for the scanner to authenticate to the database and access the data for classification. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `cloudsql.instances.restart` | Restart a Cloud SQL instance. This is used during the instance restore workflow to apply configurations or recover the temporary instance if needed. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `cloudsql.users.create` | Create a new user. This is used to create a temporary service user on the restored Cloud SQL instance, granting the scanner access to the data. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `cloudsql.users.delete` | Delete a user. This allows for the removal of the temporary service user from the Cloud SQL instance after the scan is complete. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `cloudsql.users.get` | Retrieve user details. This allows the system to verify that the temporary user has been correctly created on the instance and has the appropriate attributes. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `roles/bigtable.admin` | Grant full administrative control over Bigtable instances and clusters. This is required to manage the lifecycle of Bigtable resources used during data classification and analysis, including the creation and deletion of temporary backups. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `secretmanager.secrets.update` | Update secret metadata. This is used to modify labels or settings on secrets, such as marking them for replication or tracking ownership. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `secretmanager.versions.access` | Access secret payloads. This permission allows the scanner to retrieve the actual sensitive value (e.g., a password) stored in a secret version to authenticate against a target. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `secretmanager.versions.destroy` | Destroy a secret version. This permanently removes a specific version of a secret payload, ensuring that old credentials cannot be recovered. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `secretmanager.versions.disable` | Disable a secret version. This makes a specific version of a secret inaccessible, which can be used to revoke access to old credentials immediately. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `secretmanager.versions.enable` | Enable a secret version. This allows a previously disabled secret version to be accessed again if necessary for a specific operation. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `secretmanager.versions.get` | View secret version metadata. This allows the system to check the state (enabled/disabled) of a secret version before attempting to access it. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `secretmanager.versions.list` | List secret versions. This provides a history of the values stored in a secret, allowing for management of version lifecycle and cleanup. This runtime permission is needed at the monitored project level, not at the outpost project. |
