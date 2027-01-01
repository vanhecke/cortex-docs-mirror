---
description: >-
  Review the Google Cloud permissions that Cortex Data Security uses to scan
  Cloud SQL data in an outpost.
tags:
  - cortex-data-security
---

# DSPM Cloud SQL role (dspmCloudSql\_{suffix})

Custom IAM role that lets Cortex Data Security restore Cloud SQL backups to temporary instances in the outpost project. DSPM scans the temporary instance instead of your live database.

|                  |                                                                                   |
| ---------------- | --------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                |
| Assigned to      | The Cortex Data Security service account (`cortex-engine`).                       |
| Assignment scope | Outpost project only.                                                             |
| Used by          | Cortex Data Security, to manage the temporary Cloud SQL instances for DSPM scans. |

**`dspmCloudSql_{suffix}` permissions:**

| Permission                         | Purpose                                                                                                                                                                                                 |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cloudsql.databases.create`        | Create databases. This is performed as part of an instance restore operation. It allows the creation of a temporary database copy for safe scanning without impacting the live production database.     |
| `cloudsql.databases.delete`        | Delete databases. This is used to clean up temporary databases created for scanning once the analysis is complete, ensuring no residual data remains in the environment.                                |
| `cloudsql.databases.get`           | Retrieve database details. This allows the system to verify the configuration and status of the database during the restore and scan operation to ensure it is ready for access.                        |
| `cloudsql.databases.list`          | List databases. This provides visibility into the databases present on an instance, which is necessary for identifying targets for restore and scanning.                                                |
| `cloudsql.databases.update`        | Modify database properties. This is used during the instance restore operation to configure the temporary database correctly for access and scanning.                                                   |
| `cloudsql.instances.create`        | Create a Cloud SQL instance. This is used to create a temporary instance for restoring backups. This enables analysis of the data in an isolated environment without affecting the production instance. |
| `cloudsql.instances.delete`        | Delete Cloud SQL instances. This is a critical cleanup permission. It allows the removal of the temporary instance created for scanning once the task is finished.                                      |
| `cloudsql.instances.get`           | Retrieve instance details. This provides necessary metadata about the Cloud SQL instance to ensure it is ready for scanning or restore operations.                                                      |
| `cloudsql.instances.list`          | List Cloud SQL instances. This allows the system to discover instances and verify the presence of the temporary instance created for scanning.                                                          |
| `cloudsql.instances.restoreBackup` | Restore a Cloud SQL instance from a backup. This is the core action for safe scanning. It allows Cortex to restore data to a new, temporary instance for analysis, leaving the source untouched.        |
| `cloudsql.instances.update`        | Modify Cloud SQL instance properties. This is used to configure the temporary instance, such as adjusting network settings to allow the scanner to connect.                                             |
| `cloudsql.users.list`              | List all users on a Cloud SQL instance. This is used to manage users on the temporary instance during the restore and scan process.                                                                     |
| `cloudsql.users.update`            | Modify user settings. This allows the system to update the password or permissions of the temporary user on the Cloud SQL instance to ensure access.                                                    |
