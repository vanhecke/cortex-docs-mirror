# Kubernetes Security permissions
> Review the Microsoft Azure Kubernetes Security permissions that Cortex XDR requests during cloud onboarding, organized by role and policy.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/kubernetes-security

Opt-in. Cortex XDR onboarding provisions read-only Kubernetes roles that let Cortex XDR assess the posture of your managed Kubernetes clusters. Access is agentless: Cortex XDR authenticates with a short-lived token at scan time and creates no cloud-side configuration or tags on your clusters, so offboarding removes only the role and leaves nothing behind on your clusters.

The following table lists the roles and policies that Cortex XDR uses for Kubernetes Security:

| Role or policy | Description | Created when |
|---|---|---|
| [KSPMAgentlessK8sReader](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/kubernetes-security/kspmagentlessk8sreader.md) | Cortex XDR provisions the `KSPMAgentlessK8sReader` custom role and assigns it to the Cortex XDR principal at the subscription scope, granting read-only Kubernetes API access to your Azure Kubernetes Service (AKS) clusters. | Kubernetes Security capability enabled. |
