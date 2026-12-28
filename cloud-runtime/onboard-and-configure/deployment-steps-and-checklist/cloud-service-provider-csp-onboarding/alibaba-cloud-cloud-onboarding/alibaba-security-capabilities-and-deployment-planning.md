---
description: >-
  Plan Alibaba Cloud onboarding by reviewing Cortex Cloud security capabilities
  and deployment requirements.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Alibaba security capabilities and deployment planning

## **Security capabilities and deployment planning**

Plan your deployment by reviewing the security capabilities available for Alibaba Cloud. The onboarding process deploys the capabilities using a single Terraform connector template. Alibaba Cloud onboarding currently supports three capabilities: Discovery, Permissions, and agentless disk scanning (optional). No additional capabilities (such as data security, audit logs, registry scanning, serverless scanning, or automation) are currently supported.

### **Core capabilities (Discovery and Permissions)**

The Discovery and Permissions capabilities are mandatory and are deployed automatically when you onboard an Alibaba Cloud account to Cortex Cloud. Discovery inventories cloud resources across supported services, while Permissions analyzes IAM configurations and monitors access policies.

| Module      | Identity created              | Resources created                                         | Purpose                                                                                                                      | Regional scope                    |
| ----------- | ----------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| Discovery   | CortexPlatformRole (RAM role) | RAM Role, Custom Policy, Policy Attachment, OIDC Provider | Read-only discovery and inventory of Alibaba Cloud resources across ECS, OSS, VPC, RDS, SLB, CEN, ActionTrail, NAS, and SLS. | All supported internal regions.   |
| Permissions | CortexPlatformRole (RAM role) | RAM Role, Custom Policy, Policy Attachment, OIDC Provider | IAM permission analysis and monitoring across RAM users, roles, groups, and policies.                                        | Global (RAM is a global service). |

### Agentless disk scanning (optional)

Agentless disk scanning detects vulnerabilities, malware, and secrets on ECS instance disks without installing an agent. When you enable it, the authentication template creates or reuses the following resources in your Alibaba Cloud account.

| Resource       | Name                                            | Purpose                                                                                                                                                                                           | Regional scope       |
| -------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| KMS key        | Default customer-managed key for ECS encryption | Encrypts the disk snapshots that Cortex Cloud creates for scanning. Cortex Cloud reuses an existing default key if one exists. When you offboard, Cortex Cloud disables only the keys it created. | Each region in scope |
| RAM role       | `AliyunECSDiskEncryptDefaultRole`               | Lets the ECS service encrypt disks and snapshots with the KMS key. If the role already exists, Cortex Cloud adds the required trust and keeps your existing configuration.                        | Global               |
| RAM role       | `AliyunECSShareEncryptSnapshotDefaultRole`      | Lets the Cortex Cloud scanning account use encrypted snapshots shared with it. If the role already exists, Cortex Cloud adds the required trust and keeps your existing configuration.            | Global               |
| Resource share | `ADS-<suffix>-<region>`                         | Shares the encrypted snapshots with the Cortex Cloud scanning account for the duration of the scan.                                                                                               | Each region in scope |
| RAM policy     | `CortexADSPolicy-<suffix>`                      | Grants the Cortex Cloud platform role the tag-scoped permissions to create, share, and delete the snapshots used for scanning. Attached to the existing Cortex Cloud platform role.               | Global               |

### **Read-only permissions by service**

The Terraform template provisions a custom RAM policy with read-only permissions grouped by Alibaba Cloud service:

<table><thead><tr><th width="146.5703125">Service</th><th>Permissions</th></tr></thead><tbody><tr><td>ECS</td><td>DescribeInstances, DescribeDisks, DescribeInstanceRamRole, DescribeSecurityGroups, DescribeSecurityGroupAttribute</td></tr><tr><td>OSS</td><td>ListBuckets, GetBucketInfo, GetBucketLogging, GetBucketVersioning</td></tr><tr><td>RAM</td><td>ListUsers, ListRoles, ListGroups, ListPolicies, GetPolicy, GetPolicyVersion, ListPoliciesForUser, ListPoliciesForRole, ListPoliciesForGroup, GetLoginProfile, GetUserMFAInfo, ListAccessKeys, GetPasswordPolicy</td></tr><tr><td>RDS</td><td>DescribeDBInstances, DescribeDBInstanceIPArrayList, DescribeDBInstanceSSL, DescribeDBInstanceEncryptionKey, DescribeDBInstanceTDE, DescribeDBInstanceAttribute</td></tr><tr><td>VPC</td><td>DescribeVpcs, DescribeFlowLogs, DescribeVpnConnections, DescribeVpnConnection, DescribeSslVpnServers</td></tr><tr><td>SLB</td><td>DescribeLoadBalancers, DescribeLoadBalancerAttribute, DescribeVServerGroups, DescribeMasterSlaveServerGroups, DescribeCACertificates, ListTLSCipherPolicies, DescribeLoadBalancerHTTPSListenerAttribute</td></tr><tr><td>ActionTrail</td><td>DescribeTrails, GetTrailStatus</td></tr><tr><td>CEN</td><td>DescribeCens, DescribeCenInterRegionBandwidthLimits</td></tr><tr><td>NAS</td><td>DescribeFileSystems</td></tr><tr><td>SLS</td><td>ListProject, GetProjectPolicy</td></tr></tbody></table>
