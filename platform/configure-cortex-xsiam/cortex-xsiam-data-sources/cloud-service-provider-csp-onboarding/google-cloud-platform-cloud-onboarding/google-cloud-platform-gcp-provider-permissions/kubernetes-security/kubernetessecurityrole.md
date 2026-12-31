# KubernetesSecurityRole
> Review the Google Cloud Platform (GCP) permissions that Cortex requests for the KubernetesSecurityRole role in the Kubernetes Security capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/kubernetes-security/kubernetessecurityrole, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/kubernetes-security/kubernetessecurityrole, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/kubernetes-security/kubernetessecurityrole, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/kubernetes-security/kubernetessecurityrole, data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/kubernetes-security/kubernetessecurityrole

Cortex provisions the `KubernetesSecurityRole` custom role and binds it to the Cortex service account with a single read-only permission, granting read-only Kubernetes API access to your Google Kubernetes Engine (GKE) clusters. You deploy the role at the level you onboard, and the role scope follows that level: project (account), folder (account group), or organization. The role grants no more than the one permission the capability requires, and Cortex acquires access at scan time through a short-lived OAuth2 token rather than a persistent credential.

Created when: Kubernetes Security capability enabled.
Bound to: Cortex service account.
Scope: Project (account), folder (account group), or organization, depending on your onboarding level.

**`KubernetesSecurityRole` permissions:**

| Permission | Purpose |
|---|---|
| container.secrets.list | List the Kubernetes secrets in your GKE clusters. Cortex uses this to inventory secret objects and assess secret posture based on metadata such as name, namespace, type, and key presence, as part of Kubernetes Security posture management. This is a read-only, sensitive permission: GKE does not provide a narrower way to access the metadata Cortex needs, so the response also includes complete secret objects, whose values are base64-encoded rather than encrypted. Cortex posture checks evaluate secret metadata and do not require the secret values themselves, and Cortex does not modify any cluster configuration. This is the least-privilege GKE permission that preserves the secret posture coverage, so you get security coverage of your GKE clusters without granting write access to your workloads. |
