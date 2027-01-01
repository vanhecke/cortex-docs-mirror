---
description: >-
  Review the Google Cloud base permissions that every Cortex Data Security
  outpost needs, organized by role.
tags:
  - cortex-data-security
---

# Required base permissions

Required base permissions let Cortex Data Security run the outpost. Cortex Data Security creates temporary scanner VMs, exchanges scan data with them through Cloud Storage buckets, and deletes the VMs after the scan.

The following table lists the roles that every outpost uses:

| Role or policy                                                                                                                         | Description                                                                                                                            | Created           |
| -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| [Customer data bucket export role (dspmCustomerDataStorage\_{suffix})](required-base-permissions/dspmcustomerdatastorage)              | Lets Google Cloud services write and delete exported data for DSPM scans. Covers only the outpost's customer data buckets.             | For every outpost |
| [Customer data bucket delete role (dspmDeleteCustomerDataStorage\_{suffix})](required-base-permissions/dspmdeletecustomerdatastorage)  | Lets Cortex Data Security delete exported data as soon as it is no longer needed. Covers only the outpost's customer data buckets.     | For every outpost |
| [Compute Admin (roles/compute.admin)](required-base-permissions/roles-compute-admin)                                                   | Lets Cortex Data Security create, manage, and delete the scanner and proxy VMs, disks, and snapshots. Covers only the outpost project. | For every outpost |
| [Service Account Token Creator (roles/iam.serviceAccountTokenCreator)](required-base-permissions/roles-iam-serviceaccounttokencreator) | Lets Cortex Data Security get short-lived credentials for the `cortex-engine` service account. Covers only this service account.       | For every outpost |
| [Service Account User (roles/iam.serviceAccountUser)](required-base-permissions/roles-iam-serviceaccountuser)                          | Lets Cortex Data Security start VMs that run as the scanner and proxy service accounts. Covers only these service accounts.            | For every outpost |
| [Pub/Sub Subscriber (roles/pubsub.subscriber)](required-base-permissions/roles-pubsub-subscriber)                                      | Lets Cortex Data Security receive messages about new scan data. Covers only the outpost's Pub/Sub subscription.                        | For every outpost |
| [Scan runner bucket role (scanRunnerBucketRole\_{suffix})](required-base-permissions/scanrunnerbucketrole)                             | Lets Cortex Data Security and the scanner VMs exchange scan data. Covers only the outpost's communication bucket.                      | For every outpost |
