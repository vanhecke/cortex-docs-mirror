# Kubernetes Security permissions
> Review the Amazon Web Services (AWS) Kubernetes Security permissions that Cortex Data Security requests during cloud onboarding, organized by role and policy.
Applies to: DSPM
src: data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/kubernetes-security

Opt-in (AWS-only feature). Installs a tightly-scoped EKS access entry on each customer EKS cluster, granting Cortex Data Security read-only Kubernetes API access (`AmazonEKSAdminViewPolicy`) for cluster posture assessment. All access entries are tag-scoped to `managed_by=paloaltonetworks`, so Cortex Data Security can only manage entries it created itself.

The following table lists the roles and policies that Cortex Data Security uses for Kubernetes Security:

| Role or policy | Description | Created when |
|---|---|---|
| [Kubernetes Security Policy (Cortex-K8s-Security-Policy)](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/kubernetes-security/kubernetes-security-policy-cortex-k8s-security-policy.md) | A customer-managed policy that lets Cortex Data Security install one EKS access entry per cluster, associate it with the AWS-managed `AmazonEKSAdminViewPolicy` (read-only Kubernetes API access), and remove it on off-boarding. | Kubernetes Security capability enabled. |
