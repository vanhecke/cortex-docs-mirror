---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex XDR requests
  for the KubernetesSecurityRole role in the Kubernetes Security capability.
tags:
  - cortex-xdr
---

# KubernetesSecurityRole

Cortex XDR provisions the `KubernetesSecurityRole` custom role and binds it to the Cortex XDR service account with a single read-only permission, granting read-only Kubernetes API access to your Google Kubernetes Engine (GKE) clusters. You deploy the role at the level you onboard, and the role scope follows that level: project (account), folder (account group), or organization. The role grants no more than the one permission the capability requires, and Cortex XDR acquires access at scan time through a short-lived OAuth2 token rather than a persistent credential.

|              |                                                                                                 |
| ------------ | ----------------------------------------------------------------------------------------------- |
| Created when | Kubernetes Security capability enabled.                                                         |
| Bound to     | Cortex XDR service account.                                                                     |
| Scope        | Project (account), folder (account group), or organization, depending on your onboarding level. |

**`KubernetesSecurityRole` permissions:**

| Permission             | Purpose                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| container.secrets.list | List the Kubernetes secrets in your GKE clusters. Cortex XDR uses this to inventory secret objects and assess secret posture based on metadata such as name, namespace, type, and key presence, as part of Kubernetes Security posture management. This is a read-only, sensitive permission: GKE does not provide a narrower way to access the metadata Cortex XDR needs, so the response also includes complete secret objects, whose values are base64-encoded rather than encrypted. Cortex XDR posture checks evaluate secret metadata and do not require the secret values themselves, and Cortex XDR does not modify any cluster configuration. This is the least-privilege GKE permission that preserves the secret posture coverage, so you get security coverage of your GKE clusters without granting write access to your workloads. |
