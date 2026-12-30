# Agentless disk scanning permissions

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Alibaba Cloud cloud onboarding > Alibaba Cloud provider permissions > Agentless disk scanning permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/agentless-disk-scanning
Products: cortex-cloud, cortex-cloud-runtime
Summary: Review the Alibaba Cloud Agentless disk scanning permissions that Cortex Cloud requests during cloud onboarding, organized by role and policy.
Agentless disk scanning detects vulnerabilities, malware, and secrets on ECS instance disks and custom images without installing an agent. Cortex Cloud creates encrypted snapshots or image copies of the disks in your account, shares them with the Cortex Cloud scanning account for the duration of the scan, and then deletes them. Cortex Cloud requests the permissions in this section only when you enable agentless disk scanning.

For the resources that the authentication template creates or reuses for agentless disk scanning, such as the KMS key and the resource share, see [Alibaba Cloud security capabilities and deployment planning](../alibaba-security-capabilities-and-deployment-planning.md).

The following table lists the roles and policies that Cortex Cloud uses for Agentless disk scanning:

| Role or policy | Description | Created when |
| --- | --- | --- |
| [Agentless disk scanning policy (CortexADSPolicy-{suffix})](agentless-disk-scanning/agentless-disk-scanning-policy-cortexadspolicy-suffix.md) | This custom RAM policy grants the Cortex Cloud platform role the permissions to create, share, and delete the temporary snapshots and image copies used for scanning. | Account onboarding, when you enable agentless disk scanning. |
| [ECS disk encryption role (AliyunECSDiskEncryptDefaultRole)](agentless-disk-scanning/ecs-disk-encryption-role-aliyunecsdiskencryptdefaultrole.md) | This Alibaba Cloud default service role lets the ECS service use the KMS key to encrypt the disks and snapshots that Cortex Cloud creates for scanning. | Account onboarding, when you enable agentless disk scanning and the role doesn't already exist. |
| [Encrypted snapshot sharing role (AliyunECSShareEncryptSnapshotDefaultRole)](agentless-disk-scanning/encrypted-snapshot-sharing-role-aliyunecsshareencryptsnapshotdefaultrole.md) | This Alibaba Cloud default service role lets the ECS service in the Cortex Cloud scanning account use the encrypted snapshots that you share with it. | Account onboarding, when you enable agentless disk scanning and the role doesn't already exist. |
