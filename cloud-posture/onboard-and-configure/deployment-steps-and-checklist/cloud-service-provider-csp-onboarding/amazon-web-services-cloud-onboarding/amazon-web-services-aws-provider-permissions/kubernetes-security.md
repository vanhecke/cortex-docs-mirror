---
description: >-
  Review the Amazon Web Services (AWS) Kubernetes Security permissions that
  Cortex Cloud requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Kubernetes Security permissions

Opt-in (AWS-only feature). Installs a tightly-scoped EKS access entry on each customer EKS cluster, granting Cortex Cloud read-only Kubernetes API access (`AmazonEKSAdminViewPolicy`) for cluster posture assessment. All access entries are tag-scoped to `managed_by=paloaltonetworks`, so Cortex Cloud can only manage entries it created itself.

The following table lists the roles and policies that Cortex Cloud uses for Kubernetes Security:

| Role or policy                                                                                                                       | Description                                                                                                                                                                                                               | Created when                            |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| [Kubernetes Security Policy (Cortex-K8s-Security-Policy)](kubernetes-security/kubernetes-security-policy-cortex-k8s-security-policy) | A customer-managed policy that lets Cortex Cloud install one EKS access entry per cluster, associate it with the AWS-managed `AmazonEKSAdminViewPolicy` (read-only Kubernetes API access), and remove it on off-boarding. | Kubernetes Security capability enabled. |
