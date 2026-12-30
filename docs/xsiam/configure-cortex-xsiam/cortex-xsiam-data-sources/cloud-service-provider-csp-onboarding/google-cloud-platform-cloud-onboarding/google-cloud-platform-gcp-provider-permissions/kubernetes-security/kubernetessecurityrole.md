# KubernetesSecurityRole

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > Kubernetes Security permissions > KubernetesSecurityRole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/kubernetes-security/kubernetessecurityrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/kubernetes-security/kubernetessecurityrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/kubernetes-security/kubernetessecurityrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/kubernetes-security/kubernetessecurityrole
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/kubernetes-security/kubernetessecurityrole
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex XSIAM requests for the KubernetesSecurityRole role in the Kubernetes Security capability.

Cortex XSIAM provisions the `KubernetesSecurityRole` custom role and binds it to the Cortex XSIAM service account with a single read-only permission, granting read-only Kubernetes API access to your Google Kubernetes Engine (GKE) clusters. You deploy the role at the level you onboard, and the role scope follows that level: project (account), folder (account group), or organization. The role grants no more than the one permission the capability requires, and Cortex XSIAM acquires access at scan time through a short-lived OAuth2 token rather than a persistent credential.

|  |  |
| --- | --- |
| Created when | Kubernetes Security capability enabled. |
| Bound to | Cortex XSIAM service account. |
| Scope | Project (account), folder (account group), or organization, depending on your onboarding level. |

**`KubernetesSecurityRole` permissions:**

**container.secrets.list**
- Purpose: List the Kubernetes secrets in your GKE clusters. Cortex XSIAM uses this to inventory secret objects and assess secret posture based on metadata such as name, namespace, type, and key presence, as part of Kubernetes Security posture management. This is a read-only, sensitive permission: GKE does not provide a narrower way to access the metadata Cortex XSIAM needs, so the response also includes complete secret objects, whose values are base64-encoded rather than encrypted. Cortex XSIAM posture checks evaluate secret metadata and do not require the secret values themselves, and Cortex XSIAM does not modify any cluster configuration. This is the least-privilege GKE permission that preserves the secret posture coverage, so you get security coverage of your GKE clusters without granting write access to your workloads.
