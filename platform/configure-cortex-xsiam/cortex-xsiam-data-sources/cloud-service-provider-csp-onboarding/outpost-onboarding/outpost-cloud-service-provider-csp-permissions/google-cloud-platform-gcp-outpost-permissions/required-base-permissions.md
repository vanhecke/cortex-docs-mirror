# Required base permissions
> Review the Google Cloud base permissions that every Cortex XSIAM outpost needs, organized by role.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions

Required base permissions let Cortex XSIAM run the outpost. Cortex XSIAM creates temporary scanner VMs, exchanges scan data with them through Cloud Storage buckets, and deletes the VMs after the scan.

The following table lists the roles that every outpost uses:

| Role or policy | Description | Created |
|---|---|---|
| [Customer data bucket export role (dspmCustomerDataStorage\_{suffix})](required-base-permissions/dspmcustomerdatastorage.md) | Lets Google Cloud services write and delete exported data for DSPM scans. Covers only the outpost's customer data buckets. | For every outpost |
| [Customer data bucket delete role (dspmDeleteCustomerDataStorage\_{suffix})](required-base-permissions/dspmdeletecustomerdatastorage.md) | Lets Cortex XSIAM delete exported data as soon as it is no longer needed. Covers only the outpost's customer data buckets. | For every outpost |
| [Compute Admin (roles/compute.admin)](required-base-permissions/roles-compute-admin.md) | Lets Cortex XSIAM create, manage, and delete the scanner and proxy VMs, disks, and snapshots. Covers only the outpost project. | For every outpost |
| [Service Account Token Creator (roles/iam.serviceAccountTokenCreator)](required-base-permissions/roles-iam-serviceaccounttokencreator.md) | Lets Cortex XSIAM get short-lived credentials for the `cortex-engine` service account. Covers only this service account. | For every outpost |
| [Service Account User (roles/iam.serviceAccountUser)](required-base-permissions/roles-iam-serviceaccountuser.md) | Lets Cortex XSIAM start VMs that run as the scanner and proxy service accounts. Covers only these service accounts. | For every outpost |
| [Pub/Sub Subscriber (roles/pubsub.subscriber)](required-base-permissions/roles-pubsub-subscriber.md) | Lets Cortex XSIAM receive messages about new scan data. Covers only the outpost's Pub/Sub subscription. | For every outpost |
| [Scan runner bucket role (scanRunnerBucketRole\_{suffix})](required-base-permissions/scanrunnerbucketrole.md) | Lets Cortex XSIAM and the scanner VMs exchange scan data. Covers only the outpost's communication bucket. | For every outpost |
