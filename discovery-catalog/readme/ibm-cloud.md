---
tags:
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-xsiam
---

# IBM Cloud Services

| RIT Name                              | Provider   | Service                                    | Action                          | Asset Type                                 |
| ------------------------------------- | ---------- | ------------------------------------------ | ------------------------------- | ------------------------------------------ |
| ibm-activity-tracker-route            | ibm\_cloud | atracker                                   | list                            | IBM\_ACTIVITY\_TRACKER\_ROUTE              |
| ibm-activity-tracker-route            | ibm\_cloud | global-search-tagging                      | v2 (via ibm-resource-tags)      | IBM\_ACTIVITY\_TRACKER\_ROUTE              |
| ibm-activity-tracker-setting          | ibm\_cloud | atracker                                   | get                             | IBM\_ACTIVITY\_TRACKER\_SETTING            |
| ibm-activity-tracker-target           | ibm\_cloud | atracker                                   | list                            | IBM\_ACTIVITY\_TRACKER\_TARGET             |
| ibm-activity-tracker-target           | ibm\_cloud | global-search-tagging                      | v2 (via ibm-resource-tags)      | IBM\_ACTIVITY\_TRACKER\_TARGET             |
| ibm-container-registry-image          | ibm\_cloud | container-registry                         | list                            | IBM\_CONTAINER\_REGISTRY\_IMAGE            |
| ibm-event-streams-instance            | ibm\_cloud | global-search-tagging                      | v2 (via ibm-resource-tags)      | IBM\_EVENT\_STREAMS\_INSTANCE              |
| ibm-event-streams-instance            | ibm\_cloud | resource-controller                        | retrieve                        | IBM\_EVENT\_STREAMS\_INSTANCE              |
| ibm-iam-access-group                  | ibm\_cloud | iam-access-groups                          | list                            | IBM\_IAM\_ACCESS\_GROUP                    |
| ibm-iam-access-group-member           | ibm\_cloud | iam-access-groups                          | list                            | IBM\_IAM\_ACCESS\_GROUP\_MEMBER            |
| ibm-iam-identity-account-setting      | ibm\_cloud | iam-identity-token-api                     | getAccountSettings              | IBM\_IAM\_ACCOUNT                          |
| ibm-iam-policy                        | ibm\_cloud | iam-policy-management                      | list                            | IBM\_IAM\_POLICY                           |
| ibm-iam-role                          | ibm\_cloud | iam-policy-management                      | list                            | IBM\_IAM\_ROLE                             |
| ibm-iam-service-id                    | ibm\_cloud | iam-identity-token-api                     | list                            | IBM\_IAM\_SERVICE\_ID                      |
| ibm-iam-trusted-profile               | ibm\_cloud | iam-identity-token-api                     | list                            | IBM\_IAM\_TRUSTED\_PROFILE                 |
| ibm-iam-user                          | ibm\_cloud | user-management                            | get                             | IBM\_IAM\_USER                             |
| ibm-iam-user                          | ibm\_cloud | user-management                            | list                            | IBM\_IAM\_USER                             |
| ibm-key-protect-instance-policy       | ibm\_cloud | key-protect                                | getInstancePolicy               | IBM\_KEY\_PROTECT\_INSTANCE\_POLICY        |
| ibm-key-protect-key                   | ibm\_cloud | key-protect                                | getKeys                         | IBM\_KEY\_PROTECT\_KEY                     |
| ibm-key-protect-key                   | ibm\_cloud | key-protect                                | getPolicy                       | IBM\_KEY\_PROTECT\_KEY                     |
| ibm-key-protect-registration          | ibm\_cloud | key-protect                                | getRegistrationsAllKeys         | IBM\_KEY\_PROTECT\_REGISTRATION            |
| ibm-kubernetes-cluster                | ibm\_cloud | kubernetes-containers-v1-v2                | vpc\_get\_clusters              | IBM\_KUBERNETES\_CLUSTER                   |
| ibm-kubernetes-worker                 | ibm\_cloud | kubernetes-containers-v1-v2                | vpc\_get\_workers               | IBM\_KUBERNETES\_WORKER                    |
| ibm-mysql-deployment-info             | ibm\_cloud | cloud-databases-api-cloud-databases-api-v5 | getAllowlist                    | IBM\_MYSQL\_DEPLOYMENT                     |
| ibm-mysql-deployment-info             | ibm\_cloud | cloud-databases-api-cloud-databases-api-v5 | getDeploymentInfo               | IBM\_MYSQL\_DEPLOYMENT                     |
| ibm-object-storage-bucket             | ibm\_cloud | cloud-object-storage                       | GetBucketCors                   | IBM\_CLOUD\_OBJECT\_STORAGE\_BUCKET        |
| ibm-object-storage-bucket             | ibm\_cloud | cloud-object-storage                       | GetBucketLifecycleConfiguration | IBM\_CLOUD\_OBJECT\_STORAGE\_BUCKET        |
| ibm-object-storage-bucket             | ibm\_cloud | cloud-object-storage                       | ListBuckets                     | IBM\_CLOUD\_OBJECT\_STORAGE\_BUCKET        |
| ibm-postgresql-deployment-info        | ibm\_cloud | cloud-databases-api-cloud-databases-api-v5 | getAllowlist                    | IBM\_POSTGRESQL\_DEPLOYMENT                |
| ibm-postgresql-deployment-info        | ibm\_cloud | cloud-databases-api-cloud-databases-api-v5 | getDeploymentInfo               | IBM\_POSTGRESQL\_DEPLOYMENT                |
| ibm-resource-instances                | ibm\_cloud | resource-controller                        | list                            | —                                          |
| ibm-resource-tags                     | ibm\_cloud | search                                     | v2                              | —                                          |
| ibm-secret-manager-secret             | ibm\_cloud | secrets-manager-secrets-manager-v2         | list                            | IBM\_SECRETS\_MANAGER\_SECRET              |
| ibm-secret-manager-secret-group       | ibm\_cloud | secrets-manager-secrets-manager-v2         | list                            | IBM\_SECRETS\_MANAGER\_SECRET\_GROUP       |
| ibm-vpc                               | ibm\_cloud | vpc                                        | list                            | IBM\_NETWORKING\_VPC                       |
| ibm-vpc-block-storage-snapshot        | ibm\_cloud | vpc                                        | list                            | IBM\_BLOCK\_STORAGE\_SNAPSHOT              |
| ibm-vpc-block-storage-volume          | ibm\_cloud | vpc                                        | list                            | IBM\_BLOCK\_STORAGE\_VOLUME                |
| ibm-vpc-flow-log-collector            | ibm\_cloud | vpc                                        | list                            | IBM\_FLOW\_LOG\_COLLECTOR                  |
| ibm-vpc-loadbalancer                  | ibm\_cloud | vpc                                        | list                            | IBM\_LOAD\_BALANCER\_VPC\_LOAD\_BALANCER   |
| ibm-vpc-network-acl                   | ibm\_cloud | vpc                                        | list                            | IBM\_NETWORKING\_NETWORK\_ACL              |
| ibm-vpc-network-public-gateway        | ibm\_cloud | vpc                                        | list                            | IBM\_NETWORKING\_PUBLIC\_GATEWAY           |
| ibm-vpc-network-security-group        | ibm\_cloud | vpc                                        | list                            | IBM\_NETWORKING\_SECURITY\_GROUP           |
| ibm-vpc-network-subnet                | ibm\_cloud | vpc                                        | list                            | IBM\_NETWORKING\_SUBNET                    |
| ibm-vpc-network-vpn-gateway           | ibm\_cloud | vpc                                        | list                            | IBM\_NETWORKING\_VPN\_GATEWAY              |
| ibm-vpc-network-vpn-ike-policy        | ibm\_cloud | vpc                                        | list                            | IBM\_NETWORKING\_VPN\_IKE\_POLICY          |
| ibm-vpc-network-vpn-ipsec-policy      | ibm\_cloud | vpc                                        | list                            | IBM\_NETWORKING\_VPN\_IPSEC\_POLICY        |
| ibm-vpc-virtual-server-image          | ibm\_cloud | vpc                                        | list                            | IBM\_VIRTUAL\_SERVER\_VPC\_IMAGE           |
| ibm-vpc-virtual-server-instance       | ibm\_cloud | vpc                                        | list                            | IBM\_VIRTUAL\_SERVER\_VPC\_INSTANCE        |
| ibm-vpc-virtual-server-instance-group | ibm\_cloud | vpc                                        | list                            | IBM\_VIRTUAL\_SERVER\_VPC\_INSTANCE\_GROUP |
