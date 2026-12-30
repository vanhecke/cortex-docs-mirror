# Base Cortex XSIAM platform role (CortexPlatformRole-{suffix})

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Alibaba Cloud cloud onboarding > Alibaba Cloud provider permissions > Base (Including Discovery Engine) permissions > Base Cortex XSIAM platform role (CortexPlatformRole-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine/base-cortex-xsiam-platform-role-cortexplatformrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine/base-cortex-cloud-platform-role-cortexplatformrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-provider-permissions/base-including-discovery-engine/base-cortex-xdr-platform-role-cortexplatformrole-suffix
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Review the Alibaba Cloud permissions that Cortex XSIAM requests for the Base Cortex XSIAM platform role (CortexPlatformRole-{suffix}) in the Base (Including Discovery Engine) capability.

This custom Alibaba Cloud RAM role contains the read-only permissions needed for Cortex XSIAM to inventory Alibaba Cloud resources and analyze RAM users, roles, groups, and policies. The role is assumed by Cortex XSIAM through Workload Identity Federation (WIF) with the customer’s existing OIDC Identity Provider. The attached policy grants no create, modify, or delete permissions on customer resources.

|  |  |
| --- | --- |
| Created when | Account onboarding only. |
| Assigned to | Cortex XSIAM (federated principal) via the customer-owned OIDC Identity Provider. |
| Assignment scope | Alibaba Cloud account. |
| Used by | Cortex XSIAM asset discovery to read metadata across the Alibaba Cloud resource types Cortex XSIAM scans, and Cortex XSIAM permissions to read RAM identities, groups, and policy attachments. |
| Regional scope | All supported international regions for resource discovery; Global for RAM (RAM is a global service). |
| Resources created | RAM Role, Custom RAM Policy (`CortexPlatformReadOnlyPolicy-{suffix}`), RAM Role-Policy Attachment. |

**`CortexPlatformReadOnlyPolicy-{suffix}` permissions**

The Terraform template provisions a custom RAM policy with read-only permissions grouped by Alibaba Cloud service. All permissions are scoped to `Resource: "*"` within the onboarded account, and every action is read-only (`Describe*`, `List*`, `Get*`).

> **Note:** **Note:** `yundun-sas` is the RAM authorization prefix that Alibaba Cloud uses for Security Center actions. It differs from the Security Center API product code (`Sas`), but it is the correct prefix for RAM policies. Alibaba Cloud system policies for Security Center, such as `AliyunYundunSASReadOnlyAccess`, use the same prefix.

| Permission | Description |
| --- | --- |
| `actiontrail:DescribeTrails` | Read ActionTrail trail configurations. Cortex XSIAM uses this to verify audit-logging coverage and trail destinations as part of security posture assessment. |
| `actiontrail:GetTrailStatus` | Read the operational status of an ActionTrail trail. Cortex XSIAM uses this to verify that audit-logging is actively recording events. |
| `cen:DescribeCenInterRegionBandwidthLimits` | Read inter-region bandwidth limits configured on CEN instances. Cortex XSIAM uses this for comprehensive asset discovery of network connectivity. |
| `cen:DescribeCens` | Read CEN instances. Cortex XSIAM uses this to inventory cross-region/cross-account network connectivity for posture assessment. |
| `ecs:DescribeDisks` | Read ECS disk metadata. Cortex XSIAM uses this to inventory block storage resources and identify disk properties and encryption states. |
| `ecs:DescribeInstanceRamRole` | Read the RAM role assigned to an ECS instance. Cortex XSIAM uses this to map instance-to-identity relationships for posture assessment. |
| `ecs:DescribeInstances` | Read ECS instance metadata. Cortex XSIAM uses this for comprehensive asset discovery and security posture assessment of compute resources across the Alibaba Cloud environment. |
| `ecs:DescribeSecurityGroupAttribute` | Read detailed rules of ECS security groups. Cortex XSIAM uses this to evaluate whether security group rules are overly permissive. |
| `ecs:DescribeSecurityGroups` | Read ECS security groups. Cortex XSIAM uses this for comprehensive asset discovery and to evaluate network security posture. |
| `log:GetProjectPolicy` | Read the resource policy of a Simple Log Service (SLS) project. Cortex XSIAM uses this to detect misconfigurations, such as a publicly accessible logging project, so you can restrict access before your log data is exposed and adhere to CSP compliance rules. |
| `log:ListProject` | List SLS projects in the account. Cortex XSIAM uses this to inventory logging projects and evaluate their configuration as part of security posture (CSPM) assessment. |
| `nas:DescribeFileSystems` | Read NAS file system metadata. Cortex XSIAM uses this to inventory file-storage resources and assess their configuration. |
| `oss:GetBucketInfo` | Read configuration and properties of OSS buckets, including ACLs, and encryption. Cortex XSIAM uses this to assess storage security posture. |
| `oss:GetBucketLogging` | Read the logging configuration of OSS buckets. Cortex XSIAM uses this to verify audit-logging coverage as part of security posture assessment. |
| `oss:GetBucketVersioning` | Read the versioning configuration of OSS buckets. Cortex XSIAM uses this to assess data protection and recoverability. |
| `oss:ListBuckets` | List OSS buckets in the account. Cortex XSIAM uses this to inventory object storage resources for asset discovery and security posture (CSPM) assessment. |
| `ram:GetLoginProfile` | Read the console login profile of a RAM user. Cortex XSIAM uses this to assess interactive-login posture (for example, password presence and MFA enforcement). |
| `ram:GetPasswordPolicy` | Read the account-level password policy. Cortex XSIAM uses this to evaluate password-policy compliance with security best practices. |
| `ram:GetPolicy` | Read RAM policy details. Cortex XSIAM uses this to evaluate the contents of attached policies for permissions analysis. |
| `ram:GetPolicyVersion` | Read a specific version of a RAM policy. Cortex XSIAM uses this to retrieve the active policy document for permissions analysis. |
| `ram:GetUserMFAInfo` | Read multi-factor authentication configuration for a RAM user. Cortex XSIAM uses this to evaluate MFA enforcement as part of identity security posture management. |
| `ram:ListAccessKeys` | List access keys for a RAM user. Cortex XSIAM uses this to assess access-key hygiene (existence, status, and age) as part of identity posture management. |
| `ram:ListGroups` | List RAM groups. Cortex XSIAM uses this to assess group-based access control configurations. |
| `ram:ListPolicies` | List RAM custom and system policies. Cortex XSIAM uses this to inventory authorization policies for permissions analysis. |
| `ram:ListPoliciesForGroup` | List policies attached to a RAM group. Cortex XSIAM uses this to assess group-level effective permissions. |
| `ram:ListPoliciesForRole` | List policies attached to a RAM role. Cortex XSIAM uses this to assess role-level effective permissions. |
| `ram:ListPoliciesForUser` | List policies attached to a RAM user. Cortex XSIAM uses this to assess user-level effective permissions. |
| `ram:ListRoles` | List RAM roles in the account. Cortex XSIAM uses this to inventory identities and map cross-account trust relationships. |
| `ram:ListUsers` | List RAM users in the account. Cortex XSIAM uses this for cloud infrastructure entitlement management (CIEM) and identity posture assessment. |
| `rds:DescribeDBInstanceAttribute` | Read detailed attributes of an RDS instance. Cortex XSIAM uses this to assess instance configurations such as networking and engine settings. |
| `rds:DescribeDBInstanceEncryptionKey` | Read the encryption-key configuration of an RDS instance. Cortex XSIAM uses this to assess customer-managed-key usage for data at rest. |
| `rds:DescribeDBInstanceIPArrayList` | Read the IP allowlist (whitelist) of an RDS instance. Cortex XSIAM uses this to evaluate database network-exposure posture. |
| `rds:DescribeDBInstanceSSL` | Read the SSL configuration of an RDS instance. Cortex XSIAM uses this to verify encryption-in-transit for database connections. |
| `rds:DescribeDBInstanceTDE` | Read the Transparent Data Encryption (TDE) status of an RDS instance. Cortex XSIAM uses this to assess database encryption posture. |
| `rds:DescribeDBInstances` | Read RDS database instance metadata. Cortex XSIAM uses this for comprehensive asset discovery and database security posture assessment. |
| `slb:DescribeCACertificates` | Read CA certificates registered with SLB. Cortex XSIAM uses this to inventory certificates used for mutual TLS. |
| `slb:DescribeLoadBalancerAttribute` | Read detailed attributes of an SLB load balancer, including listeners. Cortex XSIAM uses this to assess listener and backend configurations. |
| `slb:DescribeLoadBalancerHTTPSListenerAttribute` | Read HTTPS listener attributes (including TLS version and certificate). Cortex XSIAM uses this to assess encryption-in-transit posture for public listeners. |
| `slb:DescribeLoadBalancers` | Read SLB load balancer metadata. Cortex XSIAM uses this for comprehensive asset discovery of load-balancing resources. |
| `slb:DescribeMasterSlaveServerGroups` | Read SLB master/slave server groups. Cortex XSIAM uses this to map active-passive backend topologies for posture assessment. |
| `slb:DescribeVServerGroups` | Read SLB virtual server groups. Cortex XSIAM uses this to map load-balancer backend targets for posture assessment. |
| `slb:ListTLSCipherPolicies` | List TLS cipher policies available to SLB. Cortex XSIAM uses this to evaluate TLS configuration strength on HTTPS listeners. |
| `vpc:DescribeFlowLogs` | Read VPC flow-log configuration. Cortex XSIAM uses this to verify network-logging coverage as part of security posture assessment. |
| `vpc:DescribeSslVpnServers` | Read SSL-VPN server configurations. Cortex XSIAM uses this to assess remote-access posture and exposure. |
| `vpc:DescribeVpcs` | Read VPC metadata. Cortex XSIAM uses this for comprehensive network asset discovery and security posture assessment. |
| `vpc:DescribeVpnConnection` | Read detailed configuration of a specific VPN connection. Cortex XSIAM uses this to assess IPsec configurations and security posture. |
| `vpc:DescribeVpnConnections` | List VPN connections in the account. Cortex XSIAM uses this to inventory hybrid-connectivity resources. |

\| `yundun-sas:DescribeCloudCenterInstances` | List the assets that Security Center protects in your account (Cloud Center instances), including their agent and risk status. Cortex XSIAM uses this to inventory your Security Center protected assets, so you can evaluate them with custom policies and rules. This read-only list action does not change Security Center settings or the protected assets. | | `yundun-sas:DescribeSecurityCheckScheduleConfig` | Read the baseline check schedule that is configured in Security Center for your account. Cortex XSIAM uses this to report how often baseline checks run, so you can verify that they run as often as your security requirements call for. This read-only, account-level action does not change the schedule or any other Security Center settings. |
