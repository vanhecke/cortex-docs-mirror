---
tags:
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-xsiam
---

# October 2026

## New API Ingestions

These are the Cortex Cloud API ingestions introduced in the October 2026 release. For the complete list of API ingestions see the [Cortex Cloud Discovery Catalog](https://app.gitbook.com/o/r4DIGbR5VLvkZy3gAYsu/s/591u1z0D6Xh615uQawYw/).

| Cloud Service Provider | RIT Name                            | Service | Permission Required              | Asset Type ID                               | Action                       |
| ---------------------- | ----------------------------------- | ------- | -------------------------------- | ------------------------------------------- | ---------------------------- |
| Alibaba Cloud          | alibaba-cloud-alb-acl               | alb     | alb:ListAcls                     | ALIBABA\_CLOUD\_ALB\_ACL                    | ListAcls                     |
| Alibaba Cloud          | alibaba-cloud-alb-acl               | alb     | alb:ListAclEntries               | ALIBABA\_CLOUD\_ALB\_ACL                    | ListAclEntries               |
| Alibaba Cloud          | alibaba-cloud-alb-load-balancer     | alb     | alb:ListLoadBalancers            | ALIBABA\_CLOUD\_APPLICATION\_LOAD\_BALANCER | ListLoadBalancers            |
| Alibaba Cloud          | alibaba-cloud-alb-load-balancer     | alb     | alb:GetLoadBalancerAttribute     | ALIBABA\_CLOUD\_APPLICATION\_LOAD\_BALANCER | GetLoadBalancerAttribute     |
| Alibaba Cloud          | alibaba-cloud-alb-load-balancer     | alb     | alb:ListListeners                | ALIBABA\_CLOUD\_APPLICATION\_LOAD\_BALANCER | ListListeners                |
| Alibaba Cloud          | alibaba-cloud-alb-load-balancer     | alb     | alb:GetListenerAttribute         | ALIBABA\_CLOUD\_APPLICATION\_LOAD\_BALANCER | GetListenerAttribute         |
| Alibaba Cloud          | alibaba-cloud-alb-load-balancer     | alb     | alb:ListServerGroups             | ALIBABA\_CLOUD\_APPLICATION\_LOAD\_BALANCER | ListServerGroups             |
| Alibaba Cloud          | alibaba-cloud-alb-security-policy   | alb     | alb:ListSecurityPolicies         | ALIBABA\_CLOUD\_ALB\_SECURITY\_POLICY       | ListSecurityPolicies         |
| Alibaba Cloud          | alibaba-cloud-gateway-load-balancer | gwlb    | gwlb:ListLoadBalancers           | ALIBABA\_CLOUD\_GATEWAY\_LOAD\_BALANCER     | ListLoadBalancers            |
| Alibaba Cloud          | alibaba-cloud-nlb-load-balancer     | nlb     | nlb:ListLoadBalancers            | ALIBABA\_CLOUD\_NETWORK\_LOAD\_BALANCER     | ListLoadBalancers            |
| Alibaba Cloud          | alibaba-cloud-nlb-load-balancer     | nlb     | nlb:ListListeners                | ALIBABA\_CLOUD\_NETWORK\_LOAD\_BALANCER     | ListListeners                |
| Alibaba Cloud          | alibaba-cloud-nlb-security-policy   | nlb     | nlb:ListSecurityPolicy           | ALIBABA\_CLOUD\_NLB\_SECURITY\_POLICY       | ListSecurityPolicy           |
| Alibaba Cloud          | alibaba-cloud-tablestore-instance   | ots     | ots:ListInstance                 | ALIBABA\_CLOUD\_TABLESTORE\_INSTANCE        | ListInstances                |
| Alibaba Cloud          | alibaba-cloud-tablestore-instance   | ots     | ots:GetInstance                  | ALIBABA\_CLOUD\_TABLESTORE\_INSTANCE        | GetInstance                  |
| Alibaba Cloud          | alibaba-cloud-tablestore-instance   | ots     | ots:ListVpcInfoByInstance        | ALIBABA\_CLOUD\_TABLESTORE\_INSTANCE        | ListVpcInfoByInstance        |
| Alibaba Cloud          | alibaba-cloud-virtual-border-router | vpc     | vpc:DescribeVirtualBorderRouters | ALIBABA\_CLOUD\_VIRTUAL\_BORDER\_ROUTER     | DescribeVirtualBorderRouters |

## Updated API Ingestions

These are the Cortex Cloud API ingestions updated in the October 2026 release. For the complete list of API ingestions see the [Cortex Cloud Discovery Catalog](https://app.gitbook.com/o/r4DIGbR5VLvkZy3gAYsu/s/591u1z0D6Xh615uQawYw/).

| Cloud Service Provider | RIT Name                              | Service | Permission Required                    | Asset Type ID                               | Action                             |
| ---------------------- | ------------------------------------- | ------- | -------------------------------------- | ------------------------------------------- | ---------------------------------- |
| AWS                    | aws-ec2-describe-images               | ec2     | ec2:DescribeImages                     | EC2\_IMAGE                                  | DescribeImages                     |
| AWS                    | aws-iam-get-credential-report         | iam     | iam:GenerateCredentialReport           | AWS\_IAM\_CREDENTIAL\_REPORT                | GenerateCredentialReport           |
| AWS                    | aws-iam-get-credential-report         | iam     | iam:GetCredentialReport                | AWS\_IAM\_CREDENTIAL\_REPORT                | GetCredentialReport                |
| AWS                    | aws-iam-service-last-accessed-details | iam     | iam:GetAccountAuthorizationDetails     | AWS\_IAM\_SERVICE\_LAST\_ACCESSED\_DETAILS  | GetAccountAuthorizationDetails     |
| AWS                    | aws-iam-service-last-accessed-details | iam     | iam:GenerateServiceLastAccessedDetails | AWS\_IAM\_SERVICE\_LAST\_ACCESSED\_DETAILS  | GenerateServiceLastAccessedDetails |
| AWS                    | aws-iam-service-last-accessed-details | iam     | iam:GetServiceLastAccessedDetails      | AWS\_IAM\_SERVICE\_LAST\_ACCESSED\_DETAILS  | GetServiceLastAccessedDetails      |
| GCP                    | gcloud-compute-interfaces-list        | compute | compute.networks.list                  | GOOGLE\_COMPUTE\_ENGINE\_NETWORK\_INTERFACE | networks.list                      |
