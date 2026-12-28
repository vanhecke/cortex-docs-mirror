---
description: >-
  Review the Amazon Web Services (AWS) permissions that Cortex Data Security
  requests for the Kubernetes Security Policy (Cortex-K8s-Security-Policy) in
  the Kubernetes Security capability.
tags:
  - cortex-data-security
---

# Kubernetes Security Policy (Cortex-K8s-Security-Policy)

**Attached to `CortexPlatformRole`**

A customer-managed policy that lets Cortex Data Security install one EKS access entry per cluster, associate it with the AWS-managed `AmazonEKSAdminViewPolicy` (read-only Kubernetes API access), and remove it on off-boarding.

Every action is double-restricted: The resource ARN is scoped to EKS clusters/access-entries in the customer's own account, and also the access entry must carry the tag `managed_by=paloaltonetworks`, so Cortex Data Security cannot create, modify, or delete any EKS access entry that does not carry this tag.

|                                  |                                                                                                  |
| -------------------------------- | ------------------------------------------------------------------------------------------------ |
| Created when                     | Kubernetes Security capability enabled.                                                          |
| Attached to                      | `CortexPlatformRole`                                                                             |
| Resource scoping                 | EKS clusters / access-entries in the customer's own account.                                     |
| Tag scoping                      | Access entry must carry tag `managed_by=paloaltonetworks` (double-restricted with resource ARN). |
| Associated Kubernetes permission | AWS-managed `AmazonEKSAdminViewPolicy` (read-only Kubernetes API access).                        |

**`Cortex-K8s-Security-Policy` permissions:**

| Permission                       | Purpose                                                                                                                                                                                                                                                                                           | Scope                                                                                                                                                                                |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| eks:AssociateAccessPolicy        | Bind the AWS-managed AmazonEKSAdminViewPolicy, which grants read-only Kubernetes API access, to a Cortex Data Security-tagged access entry. The IAM condition hard-restricts the associable policy to this single ARN, so no other Kubernetes access policy can be associated through this grant. | `eks:*:${AWS::AccountId}:access-entry/*` where `eks:policyArn = arn:aws:eks::aws:cluster-access-policy/AmazonEKSAdminViewPolicy` AND `aws:ResourceTag/managed_by = paloaltonetworks` |
| eks:CreateAccessEntry            | Create an IAM-to-Kubernetes access entry on a customer EKS cluster. Cortex Data Security uses this to authenticate to the cluster's Kubernetes API. The entry must be created with the `managed_by=paloaltonetworks` tag.                                                                         | `eks:*:${AWS::AccountId}:cluster/*` where `aws:RequestTag/managed_by = paloaltonetworks`                                                                                             |
| eks:DeleteAccessEntry            | Remove a Cortex Data Security-tagged EKS access entry from a cluster. Restricted to entries with the `managed_by=paloaltonetworks` tag, so Cortex Data Security cannot delete entries it did not create itself.                                                                                   | `eks:*:${AWS::AccountId}:access-entry/*` where `aws:ResourceTag/managed_by = paloaltonetworks`                                                                                       |
| eks:ListAssociatedAccessPolicies | Read which AWS-managed Kubernetes access policies are currently bound to a Cortex Data Security-tagged EKS access entry. Cortex Data Security uses this to verify the access configuration.                                                                                                       | `eks:*:${AWS::AccountId}:access-entry/*` where `aws:ResourceTag/managed_by = paloaltonetworks`                                                                                       |
| eks:TagResource                  | Tag a Cortex Data Security-created EKS access entry with the `managed_by=paloaltonetworks` tag. This tag is what subsequently scopes all read, associate, and delete actions to Cortex Data Security-owned entries.                                                                               | `eks:*:${AWS::AccountId}:access-entry/*` where `aws:RequestTag/managed_by = paloaltonetworks`                                                                                        |
