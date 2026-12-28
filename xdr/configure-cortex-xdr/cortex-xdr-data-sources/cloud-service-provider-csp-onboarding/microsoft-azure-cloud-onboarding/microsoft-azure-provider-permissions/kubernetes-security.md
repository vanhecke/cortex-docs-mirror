---
description: >-
  Review the Microsoft Azure Kubernetes Security permissions that Cortex XDR
  requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-xdr
---

# Kubernetes Security permissions

Opt-in. Cortex XDR onboarding provisions read-only Kubernetes roles that let Cortex XDR assess the posture of your managed Kubernetes clusters. Access is agentless: Cortex XDR authenticates with a short-lived token at scan time and creates no cloud-side configuration or tags on your clusters, so offboarding removes only the role and leaves nothing behind on your clusters.

The following table lists the roles and policies that Cortex XDR uses for Kubernetes Security:

| Role or policy                                                       | Description                                                                                                                                                                                                                    | Created when                            |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------- |
| [KSPMAgentlessK8sReader](kubernetes-security/kspmagentlessk8sreader) | Cortex XDR provisions the `KSPMAgentlessK8sReader` custom role and assigns it to the Cortex XDR principal at the subscription scope, granting read-only Kubernetes API access to your Azure Kubernetes Service (AKS) clusters. | Kubernetes Security capability enabled. |
