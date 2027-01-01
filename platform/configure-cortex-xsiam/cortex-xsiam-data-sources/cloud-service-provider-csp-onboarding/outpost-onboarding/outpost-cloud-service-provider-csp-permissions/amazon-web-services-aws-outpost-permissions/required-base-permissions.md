# Required base permissions
> Review the AWS base permissions that every Cortex XSIAM outpost needs, organized by policy.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions

Required base permissions let Cortex XSIAM run the outpost. Cortex XSIAM creates temporary scanner VMs, exchanges scan data with them through Amazon S3 buckets, and deletes the VMs after the scan.

The following table lists the policies that every outpost uses:

| Role or policy | Description | Created |
|---|---|---|
| [Artifact bucket delete policy (artifact-bucket-delete-object-access)](required-base-permissions/artifact-bucket-delete-object-access.md) | Lets Cortex XSIAM delete DSPM scan data that is no longer needed. Covers only the outpost's artifact buckets, which store temporary data for DSPM scans. | For every outpost |
| [Artifact bucket list policy (artifact-bucket-list-access)](required-base-permissions/artifact-bucket-list-access.md) | Lets Cortex XSIAM and the DSPM scanner list DSPM scan data. Covers only the outpost's artifact buckets, which store temporary data for DSPM scans. | For every outpost |
| [Artifact bucket policy management (artifact-bucket-put-policy-access)](required-base-permissions/artifact-bucket-put-policy-access.md) | Lets Cortex XSIAM read and update the bucket policies that control access to DSPM scan data. Covers only the outpost's artifact buckets, which store temporary data for DSPM scans. | For every outpost |
| [Artifact bucket read and write policy (artifact-bucket-write-access)](required-base-permissions/artifact-bucket-write-access.md) | Lets the DSPM scanner read and write DSPM scan data. Covers only the outpost's artifact buckets, which store temporary data for DSPM scans. | For every outpost |
| [Cross-account access policy (assume-role-other-accounts)](required-base-permissions/assume-role-other-accounts.md) | Lets the scanners assume roles in the AWS accounts that you monitor. Works only for roles that also trust the scanner role. | For every outpost |
| [CloudFormation template bucket policy (cf-template-bucket-access)](required-base-permissions/cf-template-bucket-access.md) | Lets Cortex XSIAM read and write objects in the bucket that stores the outpost's CloudFormation templates. Covers only this bucket. | For every outpost |
| [Communication bucket access policy (cortex-communications-bucket-access)](required-base-permissions/cortex-communications-bucket-access.md) | Lets Cortex XSIAM exchange scan data with the scanners. Covers only the outpost's communication buckets. | For every outpost |
| [Proxy VM bucket access policy (cortex-communications-proxy-bucket-access)](required-base-permissions/cortex-communications-proxy-bucket-access.md) | Lets the proxy VM write its logs. Covers only the log folder in the outpost's communication buckets. | For every outpost, unless **Outpost networking** is set to **Egress routing off** |
| [Parameter Store read policy (cortex-ssm-read)](required-base-permissions/cortex-ssm-read.md) | Lets the scanners read parameters in AWS Systems Manager Parameter Store. Covers only parameters that belong to the outpost. | For every outpost |
| [DSPM encryption key policy (dspm-kms-access)](required-base-permissions/dspm-kms-access.md) | Lets the DSPM scanner use AWS KMS keys to read encrypted data in the accounts that you monitor. Works only for keys that also give the scanner access. Denies direct use of keys in the outpost account. | For every outpost |
| [Redshift scanning policy (redshit-operations)](required-base-permissions/redshit-operations.md) | Lets Cortex XSIAM use encryption keys and Availability Zones for Amazon Redshift scans, which run on a temporary copy of the data in the outpost account. | For every outpost |
| [Main outpost role core policy (saas-role-policy)](required-base-permissions/saas-role-policy.md) | Lets Cortex XSIAM assign scanner roles, read scan messages, manage scan parameters, and assume roles in the AWS accounts that you monitor. Any role that it assumes must also trust the outpost. | For every outpost |
| [Main outpost role EC2 policy (saas-role-policy-ec2)](required-base-permissions/saas-role-policy-ec2.md) | Lets Cortex XSIAM create, network, and delete the temporary scanner and proxy VMs in the outpost account. | For every outpost |
| [Scanner bucket access policy (scanner-communications-bucket-access)](required-base-permissions/scanner-communications-bucket-access.md) | Lets the scanners read scan input and write scan results. Covers only the outpost's communication buckets. | For every outpost |
