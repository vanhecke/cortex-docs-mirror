# Agentless Disk Scanning (ADS) permissions
> Review the AWS permissions that Cortex XSIAM uses for ADS scans in an outpost, organized by policy.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/ads

ADS permissions let the outpost scan the disks of your workloads without an agent. Cortex XSIAM creates temporary volumes for the scan, attaches them to a scanner VM, and deletes them after the scan.

The following table lists the policies that ADS uses:

| Role or policy | Description | Created |
|---|---|---|
| [Main outpost role EC2 policy (saas-role-policy-ec2)](ads/saas-role-policy-ec2.md) | Lets Cortex XSIAM create, attach, and delete the temporary volumes for scans in the outpost account. | For every outpost |
