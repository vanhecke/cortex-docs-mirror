---
description: >-
  Review the Google Cloud Platform (GCP) Kubernetes Security permissions that
  Cortex XDR requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-xdr
---

# Kubernetes Security permissions

Opt-in. Cortex XDR onboarding provisions read-only Kubernetes roles that let Cortex XDR assess the posture of your managed Kubernetes clusters. Access is agentless: Cortex XDR authenticates with a short-lived token at scan time and creates no cloud-side configuration or tags on your clusters, so offboarding removes only the role and leaves nothing behind on your clusters.

The following table lists the roles and policies that Cortex XDR uses for Kubernetes Security:

| Role or policy                                                       | Description                                                                                                                                                                                                                                 | Created when                            |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| [KubernetesSecurityRole](kubernetes-security/kubernetessecurityrole) | Cortex XDR provisions the `KubernetesSecurityRole` custom role and binds it to the Cortex XDR service account with a single read-only permission, granting read-only Kubernetes API access to your Google Kubernetes Engine (GKE) clusters. | Kubernetes Security capability enabled. |
