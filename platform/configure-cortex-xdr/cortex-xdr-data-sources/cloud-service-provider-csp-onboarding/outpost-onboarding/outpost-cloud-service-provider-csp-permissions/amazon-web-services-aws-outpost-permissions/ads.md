# Agentless Disk Scanning (ADS) permissions
> Review the AWS permissions that Cortex XDR uses for ADS scans in an outpost, organized by policy.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/ads

ADS permissions let the outpost scan the disks of your workloads without an agent. Cortex XDR creates temporary volumes for the scan, attaches them to a scanner VM, and deletes them after the scan.

The following table lists the policies that ADS uses:

| Role or policy | Description | Created |
|---|---|---|
| [Main outpost role EC2 policy (saas-role-policy-ec2)](ads/saas-role-policy-ec2.md) | Lets Cortex XDR create, attach, and delete the temporary volumes for scans in the outpost account. | For every outpost |
