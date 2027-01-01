# Agentless Disk Scanning (ADS) permissions
> Review the AWS permissions that Cortex uses for ADS scans in an outpost, organized by policy.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/ads, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/ads

ADS permissions let the outpost scan the disks of your workloads without an agent. Cortex creates temporary volumes for the scan, attaches them to a scanner VM, and deletes them after the scan.

The following table lists the policies that ADS uses:

| Role or policy | Description | Created |
|---|---|---|
| [Main outpost role EC2 policy (saas-role-policy-ec2)](ads/saas-role-policy-ec2.md) | Lets Cortex create, attach, and delete the temporary volumes for scans in the outpost account. | For every outpost |
